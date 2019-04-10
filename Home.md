# Example
```lua
-- Defining Class
local ExampleCar = class(function()
  private("private_function", function()
    return "can return and use privates"
  end)

  public("public_function", function()
    print(private_function())
  end)
end)

-- Creating a new instance
local Car = ExampleCar()

-- Prints "can return and use privates"
Car.public_function()

--Error: Undefined reference
Car.private_function()
```