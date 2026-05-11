# Requirements: 
1. System manages 3 elevators serving 10 floors. (0-9)
2. Users can request an elevator from any floor (hall calls). System decides which elevator to send based on proximity and direction.
3. Users inside the elevator can select their destination floor.

# Entities  
1. Elevator (class)
2. Floor (number)
3. Request (class; direction + floor)
4. ElevatorController (class)

- Will be storing state in Elevator and dispatch request in Elevator. Alternatively, dispatch requests to ElevatorController, which decides based on queue of requests and elevator state when to send them to each elevator. Elevator maintaining own state is better for scheduling. 

class ElevatorController: 
    -elevators: List<Elevators>

    **Methods:**
    +ElevatorController()
    +requestElevator(floor, direction) -> boolean 
    +step() -> void // iterating through elevators and increment their floor by 1

class Elevator:
    -floor: int
    -direction: Direction (enum)
    -requests: Set<Requests>

    **Methods:**
    +Elevator()
    +addRequests(request) -> boolean
    +step() -> void
    +getFloor() -> int
    +getDirection() -> Direction

class Request:
    // 1. hall calls: floor + direction
    // 2. destination: floor

    -floor: int
    -type: RequestType (enum)

    **Methods:**
    +Request(floor, type)
    +getFloor() -> int
    +getType() -> RequestType  

enum Direction: 
    -UP
    -DOWN
    -IDLE

enum RequestType:
    -PICKUP_UP
    -PICKUP_DOWN
    -DESTINATION