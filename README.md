# 🚗 Vehicle Registry System (C++)

## 📌 Overview

The **Vehicle Registry System** is a console-based C++ program designed to manage different types of vehicles. It demonstrates core **Object-Oriented Programming (OOP)** principles such as inheritance, polymorphism, encapsulation, and multiple inheritance.

GDB : - https://onlinegdb.com/5mgvy76MK

Users can:

* Add different types of vehicles
* Display all registered vehicles
* Search for a vehicle by ID

---

CODE



#include <iostream>
using namespace std;


class Vehicle
{

private:
    int vehicle_id;
    string vehicle_manufacture;
    string vehicle_model;
    int vehicle_year;

    static int TotalVehicle;

public:
    Vehicle()
    {

        vehicle_id = 0;
        vehicle_manufacture = "not set";
        vehicle_model = "not set";
        vehicle_year = 0;

        TotalVehicle++;
    }

    Vehicle(int id, string manufacture, string model, int year)
    {

        vehicle_id = id;
        vehicle_manufacture = manufacture;
        vehicle_model = model;
        vehicle_year = year;

        TotalVehicle++;
    }

    ~Vehicle()
    {

      
    }

    void setid(int id)
    {

        vehicle_id = id;
    }

    void setmanufactor(string manufacture)
    {

        vehicle_manufacture = manufacture;
    }

    void setmodel(string model)
    {

        vehicle_model = model;
    }

    void setyear(int year)
    {

        vehicle_year = year;
    }

    int getid()
    {

        return vehicle_id;
    }

    string getmanufactor()
    {

        return vehicle_manufacture;
    }

    string getmodel()
    {

        return vehicle_model;
    }

    int getyear()
    {

        return vehicle_year;
    }

    virtual void input()
    {

        cout << "Enter vehicle id :" << endl;
        cin >> vehicle_id;
        cin.ignore();

        cout << "Enter vehicle manufacture : " << endl;
        getline(cin, vehicle_manufacture);

        cout << "Enter vehicle model :" << endl;
        getline(cin, vehicle_model);

        cout << "Enter vehicle year" << endl;
        cin >> vehicle_year;
        cin.ignore();
    }

    virtual void Display()
    {

        cout << "vehicle id           : " << vehicle_id << endl;
        cout << "vehicle manufacture : " << vehicle_manufacture << endl;
        cout << "vehicle model        : " << vehicle_model << endl;
        cout << "vehicle year         : " << vehicle_year << endl;
    }
};

int Vehicle::TotalVehicle = 0;

class Car : public Vehicle
{

protected:
    string FuelType;

public:
    Car() : Vehicle()
    {

        FuelType = "not set";
    }

    void input()
    {

        Vehicle::input();

        cout << "enter your fueltype : " << endl;

        cin >> FuelType;
    }

    void Display()
    {

        Vehicle::Display();

        cout << "Fuel type       :" << FuelType << endl;
    }
};

class ElectricCar : public Car
{

private:
    int battryCapacity;

public:
    ElectricCar()
    {

        battryCapacity = 0;
    }

    void input()
    {

        Car::input();
        cout << "Enter your battrycapacity : " << endl;
        cin >> battryCapacity;
    }

    void Display()
    {

        Car::Display();

        cout << "Battry capacity        : " << battryCapacity << "khw" << endl;
    }
};

class Aircraft
{

protected:
    int flightRange;

public:
    Aircraft()
    {

        flightRange = 0;
    }

    void input()
    {

        cout << "Enetr your aircraft :" << endl;
        cin >> flightRange;
    }

    void Display()
    {

        cout << "FlightRange :" << flightRange << "km" << endl;
    }
};

class FlyingCar : public Car, public Aircraft
{

public:
    void input() override
    {

        Car::input();
        input();
    }

    void Display()
    {

        Car::Display();
        Display();
    }
};

class SportsCar : public ElectricCar
{

protected:
    int topSpeed;

public:
    SportsCar()
    {

        topSpeed = 0;
    }

    void input()
    {

        ElectricCar::input();
        cout << "Enter topspeed :" << endl;
        cin >> topSpeed;
    }

    void Display()
    {

        ElectricCar::Display();
        cout << "Top speed :" << topSpeed << "km/h" << endl;
    }
};

class Sedan : public Car
{

public:
    void Display()
    {

        cout << "Sedan car : " << endl;
        Car::Display();
    }
};

class SUV : public Car
{

public:
    void Display()
    {

        cout << "SUV car : " << endl;
        Car::Display();
    }
};

class VehicleRegistry
{

private:
    Vehicle *Vehicles[100];

    int count;

public:
    VehicleRegistry()
    {

        count = 0;
    }

    void AddVehicle()
    {

        int choice;

        cout << "\n1. Car" << endl;
        cout << "\n2. Electric Car" << endl;
        cout << "\n3. Fliying Car" << endl;
        cout << "\n4. Sports Car" << endl;
        cout << "\n5. Sedan" << endl;
        cout << "\n6. SUV" << endl;

        cout << "Enter your choice" << endl;
        cin >> choice;
        cin.ignore();

        if (!(cin >> choice))
        {
            cin.clear();
            cin.ignore(1000, '\n');
            cout << "Invalid Input !" << endl;

            return;
        }
        cin.ignore();

        if (count >= 100)
        {
            cout << "Registry ID Full " << endl;

            return;
        }

        else if (choice == 1)
        {
            Vehicles[count] = new Car();
        }
        else if (choice == 2)
        {
            Vehicles[count] = new ElectricCar;
        }
        else if (choice == 3)
        {
            Vehicles[count] = new FlyingCar;
        }
        else if (choice == 4)
        {
            Vehicles[count] = new SportsCar;
        }

        else if (choice == 5)
        {
            Vehicles[count] = new Sedan;
        }

        else if (choice)
        {
            Vehicles[count] = new SUV;
        }

        else
        {
            cout << "Invalid Choice" << endl;
        }

        Vehicles[count]->input();
        count++;

        cout << "\n Added Car SucessFully" << endl;
    }

    void DiplayAll()
    {

        if (count == 0)
        {
            cout << "No vehicle Found" << endl;

            return;
        }

        for (int i = 0; i < count; i++)
        {
            cout << "\n-------------------";

            Vehicles[i]->Display();
        }
    }

    void SearchID()
    {

        int id;

        cout << "Enter your id" << endl;
        cin >> id;

        for (int i = 0; i < count; i++)
        {
            if (Vehicles[i]->getid() == id)
            {
                cout << "--- vehicle found ---" << endl;

                Vehicles[i]->Display();

                return;
            }
        }

        cout << "vehicle not found" << endl;
    }

    ~VehicleRegistry()
    {

        for (int i = 0; i < count; i++)
        {
            delete Vehicles[i];
        }
    }
};

int main()
{

    VehicleRegistry Registry;

    int choice;

    do
    {
        cout << "---vehicle rigestry---" << endl;

        cout << "\n1.Add a vehicle" << endl;
        cout << "\n2.view all vehicle" << endl;
        cout << "\n3.Search by ID" << endl;
        cout << "\n4.Exit" << endl;


        cout << "Enter your choice" << endl;

        if (!(cin >> choice))
        {
            cin.clear();
            cin.ignore(1000, '\n');
            cout << "Invalid input" << endl;
            continue;
        }

        cin.ignore();

        switch (choice)
        {

        case 1:
            Registry.AddVehicle();
            break;

        case 2:
            Registry.DiplayAll();
            break;

        case 3:
            Registry.SearchID();
            break;

        case 4:

            cout << "Exit" << endl;

        default:
            break;
        }

    } while (choice != 4);

    return 0;
}


## 🧱 Class Design

### 🔹 Base Class: `Vehicle`

Stores general vehicle information:

* ID
* Manufacturer
* Model
* Year

Includes input and display functions.

---

### 🔹 Derived Classes

* **Car** → Adds fuel type
* **ElectricCar** → Adds battery capacity
* **Aircraft** → Adds flight range
* **FlyingCar** → Inherits from both Car and Aircraft
* **SportsCar** → Adds top speed
* **Sedan** → Specialized Car
* **SUV** → Specialized Car

---

## 🗂️ Vehicle Registry

### Class: `VehicleRegistry`

Manages vehicle records using an array of pointers.

### Features:

* Add vehicles of different types
* Display all vehicles
* Search vehicle by ID
* Automatically deletes memory in destructor

---

## 🖥️ Program Menu

```
--- Vehicle Registry ---

1. Add a vehicle
2. View all vehicles
3. Search by ID
4. Exit
```

---

## ⚙️ How to Compile and Run

### Compile:

```
g++ main.cpp -o vehicle_registry
```

### Run:

```
./vehicle_registry
```

---

## ⚠️ Known Issues

* Infinite recursion in `FlyingCar` input/display functions
* Duplicate input reading in menu
* Minor condition error in choice handling
* Base class destructor should be virtual

---

## 🎯 Learning Concepts

* Inheritance and multilevel inheritance
* Runtime polymorphism (virtual functions)
* Multiple inheritance
* Dynamic memory management

---

## 📌 Future Improvements

* Use `vector` instead of fixed array
* Add file handling (save/load data)
* Improve input validation
* Add automatic ID generation

* Output

* <img width="1506" height="192" alt="image" src="https://github.com/user-attachments/assets/1c9f2161-8deb-4377-99c1-621109052772" />


---

## 👨‍💻 Author

Vraj Desai
