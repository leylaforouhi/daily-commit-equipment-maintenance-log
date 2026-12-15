import json
from datetime import datetime, date, timedelta
from pathlib import Path

DATA_FILE = Path("maintenance.json")


def load_data():
    if not DATA_FILE.exists():
        return {"equipment": [], "records": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, dict):
            equipment = data.get("equipment", [])
            records = data.get("records", [])
            if isinstance(equipment, list) and isinstance(records, list):
                return {"equipment": equipment, "records": records}
    except (OSError, json.JSONDecodeError):
        pass

    print("Warning: Could not load data. Starting with an empty database.")
    return {"equipment": [], "records": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def valid_date(value):
    try:
        datetime.strptime(value, "%Y-%m-%d")
        return True
    except ValueError:
        return False


def next_id(items):
    return max(
        (item.get("id", 0) for item in items),
        default=0
    ) + 1


def add_equipment(data):
    name = input("Equipment name: ").strip()
    location = input("Location: ").strip()
    purchase_date = input("Purchase date (YYYY-MM-DD): ").strip()

    if not name:
        print("Equipment name is required.")
        return

    if not valid_date(purchase_date):
        print("Invalid date format.")
        return

    equipment = data["equipment"]
    equipment.append({
        "id": next_id(equipment),
        "name": name,
        "location": location,
        "purchase_date": purchase_date
    })

    save_data(data)
    print("Equipment registered successfully.")


def list_equipment(data):
    equipment = data["equipment"]

    if not equipment:
        print("No equipment registered.")
        return

    for item in equipment:
        print(
            f"[{item['id']}] {item['name']} | "
            f"Location: {item['location']} | "
            f"Purchased: {item['purchase_date']}"
        )


def add_maintenance(data):
    if not data["equipment"]:
        print("Register equipment before adding maintenance records.")
        return

    list_equipment(data)

    try:
        equipment_id = int(input("Equipment ID: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    equipment = next(
        (item for item in data["equipment"]
         if item.get("id") == equipment_id),
        None
    )

    if equipment is None:
        print("Equipment not found.")
        return

    service_date = input("Maintenance date (YYYY-MM-DD): ").strip()
    description = input("Maintenance description: ").strip()
    next_service = input("Next service date (YYYY-MM-DD): ").strip()

    if not valid_date(service_date):
        print("Invalid maintenance date.")
        return

    if next_service and not valid_date(next_service):
        print("Invalid next service date.")
        return

    if next_service and next_service < service_date:
        print("Next service date cannot be before maintenance date.")
        return

    records = data["records"]
    records.append({
        "id": next_id(records),
        "equipment_id": equipment_id,
        "equipment_name": equipment["name"],
        "service_date": service_date,
        "description": description,
        "next_service": next_service
    })

    save_data(data)
    print("Maintenance record saved.")


def list_records(data):
    records = data["records"]

    if not records:
        print("No maintenance records found.")
        return

    for record in sorted(
        records,
        key=lambda item: item.get("service_date", ""),
        reverse=True
    ):
        print(
            f"[{record['id']}] {record['equipment_name']} | "
            f"Date: {record['service_date']} | "
            f"Details: {record['description']} | "
            f"Next service: {record['next_service'] or 'Not scheduled'}"
        )


def upcoming_maintenance(data):
    try:
        days = int(input("Check the next how many days? "))
        if days < 0:
            raise ValueError
    except ValueError:
        print("Enter a non-negative whole number.")
        return

    today = date.today()
    deadline = today + timedelta(days=days)
    upcoming = []

    for record in data["records"]:
        value = record.get("next_service", "")
        if not valid_date(value):
            continue

        service_date = datetime.strptime(value, "%Y-%m-%d").date()

        if today <= service_date <= deadline:
            upcoming.append((service_date, record))

    if not upcoming:
        print("No upcoming maintenance scheduled.")
        return

    for service_date, record in sorted(upcoming, key=lambda x: x[0]):
        print(
            f"{record['equipment_name']} | "
            f"Service date: {service_date} | "
            f"{record['description']}"
        )


def delete_equipment(data):
    list_equipment(data)

    try:
        equipment_id = int(input("Equipment ID to delete: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    if not any(item.get("id") == equipment_id for item in data["equipment"]):
        print("Equipment not found.")
        return

    data["equipment"] = [
        item for item in data["equipment"]
        if item.get("id") != equipment_id
    ]

    data["records"] = [
        record for record in data["records"]
        if record.get("equipment_id") != equipment_id
    ]

    save_data(data)
    print("Equipment and its maintenance records deleted.")


def main():
    data = load_data()

    while True:
        print("\n=== Equipment Maintenance Manager ===")
        print("1. Register equipment")
        print("2. List equipment")
        print("3. Add maintenance record")
        print("4. List maintenance records")
        print("5. Show upcoming maintenance")
        print("6. Delete equipment")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_equipment(data)
        elif choice == "2":
            list_equipment(data)
        elif choice == "3":
            add_maintenance(data)
        elif choice == "4":
            list_records(data)
        elif choice == "5":
            upcoming_maintenance(data)
        elif choice == "6":
            delete_equipment(data)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
