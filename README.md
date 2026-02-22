# Framadate Multi-event Scheduler

## Description

This project aims to find optimal time slots for multiple events, when using form results of [Framadate](https://framadate.org/).

The main advantage of this tool is that we can ask for availability of participants for multiple events at the same time, and then find a schedule that maximizes the number of participants who can attend each event, while respecting constraints such as avoiding scheduling events too close to each other.

## Usage

### 1. Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 2. Update the `FILENAME` variable in `scheduler.ipynb` to point to your Framadate CSV file.

### 3. Run the `scheduler.ipynb` notebook to find the optimal schedule for your events.

## Future Improvements

- [ ] Allow two events with disjoint participant lists to be scheduled at the same time.
- [ ] Allow to add other constraints, such as "Event A must be scheduled before Event B", or "Event C cannot be scheduled on a specific date".

# License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
