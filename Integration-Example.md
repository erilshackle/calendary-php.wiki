# Database Integration Example

Calendary does not access your database directly. Your application loads its
own scheduling data, maps it to Calendary's format, and uses Calendary to
resolve the final availability.

This example shows a typical appointment booking flow:

```text
User selects professional + date
        ↓
GET /professionals/12/availability?date=2026-10-05
        ↓
Load professional schedule
        ↓
Load existing appointments
        ↓
Calendary resolves available slots
        ↓
Return JSON
        ↓
Frontend displays the available times
```

## Example Database

Imagine an application with the following simplified tables:

```text
professionals
    id
    appointment_duration_minutes
    appointment_interval_minutes

available_hours
    professional_id
    weekday
    start_time
    end_time
    active

appointments
    professional_id
    date_time
    duration_minutes
    status
```

The application stores its own scheduling data. Calendary only receives the
normalized availability and busy periods.

## 1. Request

Suppose the user selects professional `12` and the date `2026-10-05`.

The frontend requests:

```http
GET /professionals/12/availability?date=2026-10-05
```

## 2. Load the Professional

First, load the professional configuration from your application:

```php
$professional = $db->fetch(
    'SELECT *
     FROM professionals
     WHERE id = ?',
    [$professionalId]
);
```

For this example:

```php
$duration = (int) $professional['appointment_duration_minutes'];
$interval = (int) $professional['appointment_interval_minutes'];
```

If your application stores a break between appointments instead of the
candidate-start interval expected by Calendary, normalize that value before
passing it to the library.

For example, a 60-minute appointment with a 15-minute break would normally
produce starts every 75 minutes:

```php
$slotInterval = $duration + $interval;
```

## 3. Load Weekly Availability

Load the professional's active schedule:

```php
$rows = $db->fetchAll(
    'SELECT weekday, start_time, end_time
     FROM available_hours
     WHERE professional_id = ?
       AND active = 1',
    [$professionalId]
);
```

Now map the application's representation to Calendary:

```php
$weekly = [];

foreach ($rows as $row) {
    // Example database: 0 = Sunday, 1 = Monday, ..., 6 = Saturday
    // Calendary:          1 = Monday, ..., 7 = Sunday

    $weekday = (int) $row['weekday'];
    $isoWeekday = $weekday === 0 ? 7 : $weekday;

    $weekly[$isoWeekday][] = [
        substr($row['start_time'], 0, 5),
        substr($row['end_time'], 0, 5),
    ];
}
```

The resulting structure may look like:

```php
[
    1 => [
        ['09:00', '12:00'],
        ['14:00', '18:00'],
    ],

    2 => [
        ['09:00', '18:00'],
    ],
]
```

This is the structure expected by `Calendary::load()`.

## 4. Load Existing Appointments

For the selected date, load appointments that should occupy the
professional's calendar:

```php
$appointments = $db->fetchAll(
    'SELECT date_time, duration_minutes
     FROM appointments
     WHERE professional_id = ?
       AND DATE(date_time) = ?
       AND status IN (?, ?)',
    [
        $professionalId,
        $date,
        'pending',
        'confirmed',
    ]
);
```

Cancelled or completed appointments can be handled according to the rules of
your application.

Convert the appointments into busy periods:

```php
$busy = [];

foreach ($appointments as $appointment) {
    $start = new DateTimeImmutable(
        $appointment['date_time']
    );

    $end = $start->modify(
        '+' . (int) $appointment['duration_minutes'] . ' minutes'
    );

    $busy[] = [
        $start->format('Y-m-d H:i'),
        $end->format('Y-m-d H:i'),
    ];
}
```

Suppose the database contains:

```text
2026-10-05 10:00 → 60 minutes
2026-10-05 15:00 → 60 minutes
```

Calendary receives:

```php
[
    ['2026-10-05 10:00', '2026-10-05 11:00'],
    ['2026-10-05 15:00', '2026-10-05 16:00'],
]
```

## 5. Resolve the Selected Date

Now the database-specific work is finished.

Calendary only needs the normalized data:

```php
use Eril\Calendary\Calendary;

$calendar = Calendary::load([
    'weekly' => $weekly,
]);

$calendar
    ->timezone('Atlantic/Cape_Verde')
    ->duration($duration)
    ->interval($slotInterval)
    ->busy($busy);

$day = $calendar
    ->query()
    ->availableSlots()
    ->select('date', 'status', 'slots')
    ->on($date);
```

Return the result from your endpoint:

```php
return json_encode(
    $day,
    JSON_THROW_ON_ERROR
);
```

A response could look like:

```json
{
    "date": "2026-10-05",
    "status": "open",
    "slots": [
        {
            "start": "09:00",
            "end": "10:00",
            "available": true,
            "status": "available"
        },
        {
            "start": "11:00",
            "end": "12:00",
            "available": true,
            "status": "available"
        },
        {
            "start": "14:00",
            "end": "15:00",
            "available": true,
            "status": "available"
        },
        {
            "start": "16:00",
            "end": "17:00",
            "available": true,
            "status": "available"
        },
        {
            "start": "17:00",
            "end": "18:00",
            "available": true,
            "status": "available"
        }
    ]
}
```

Because `availableSlots()` was used, occupied slots are not included in the
response.

## 6. Display the Slots

The frontend does not need to understand the professional's schedule or
appointment conflicts.

It only consumes the resolved slots:

```js
const response = await fetch(
    '/professionals/12/availability?date=2026-10-05'
);

const day = await response.json();

const container = document.querySelector('#available-slots');

container.innerHTML = '';

for (const slot of day.slots) {
    const button = document.createElement('button');

    button.type = 'button';
    button.dataset.time = slot.start;
    button.textContent = slot.start;

    container.appendChild(button);
}
```

The user sees:

```text
09:00   11:00   14:00   16:00   17:00
```

## 7. Validate Before Booking

The availability response should not be considered a reservation.

Another user may book the same time after the frontend has loaded the
available slots.

When the booking request arrives:

```http
POST /appointments
```

with:

```json
{
    "professional_id": 12,
    "date": "2026-10-05",
    "time": "14:00"
}
```

the backend should load the current schedule and appointments again and
resolve the requested date:

```php
$day = $calendar
    ->query()
    ->on($date);

if (!$day->isAvailable($time)) {
    throw new DomainException(
        'The requested time is no longer available.'
    );
}
```

Only after this validation should the application create the appointment.

The database should also enforce the appropriate uniqueness or concurrency
rules for the booking itself.

## Where Calendary Fits

Calendary is responsible for:

```text
weekly schedule
      +
date exceptions
      +
days off / holidays
      +
busy appointments
      ↓
availability resolution
      ↓
available slots
```

Your application remains responsible for:

```text
database queries
authentication
authorization
creating appointments
transactions
concurrency
HTTP responses
frontend rendering
```

This separation allows the same Calendary rules to be used when displaying
availability and when validating a booking.
