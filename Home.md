
![Workflow movement-Page-4 drawio](https://user-images.githubusercontent.com/57393615/184914548-b62c85fa-f1ca-4711-9779-da34026df2f6.png)


Workflow of item allow to automatise actions under conditions.

Basically, a trigger will activate the workflow (example : an item is updated) who have conditions that must be respected (example : Status of item must be XXX). If Conditions ares respected, actions associated are run (example : new object with status = “XXX“ or Send a mail to xx@xxx.com)

# Algorithm

![image](https://user-images.githubusercontent.com/57393615/184914679-b14a925e-ae95-4f77-9367-e0f7d63f20d4.png)

## Triggers

A trigger is an event who will start the workflow

### List of triggers available

<html><body>
<!--StartFragment-->

Trigger | Description
-- | --
Movement Update | Workflow will be activated each time a movement is updated
Manual | Workflow will start by a call on a endpoint of the api

<!--EndFragment-->
</body>
</html>

## Eligibilities

list of criteria that must be respected to allow execution of actions

![image](https://user-images.githubusercontent.com/57393615/184915098-be11144b-4f97-44d7-9e7d-55c73b7e6740.png)

### List of operators available

<html><body>
<!--StartFragment-->

Name
--
AND
OR

<!--EndFragment-->
</body>
</html>

### List of comparison method available

<html><body>
<!--StartFragment-->

Name | Symbol | Description
-- | -- | --
Equals | = | Property must be same as value
Not Equals | != | Property must be different as value
IN | IN | Property must be equals to one of the values

<!--EndFragment-->
</body>
</html>

### Algorithm

![image](https://user-images.githubusercontent.com/57393615/184915388-2d7ff70f-8206-4e38-a687-c56c4bfc4296.png)

# Activities

To do list in case of condition succeed

![image](https://user-images.githubusercontent.com/57393615/184915522-1ca36217-5f80-4b3e-9c52-e8e834bfddc1.png)

## Algorithm 

![image](https://user-images.githubusercontent.com/57393615/184915678-d5505113-8b0a-421b-8c6e-6fbb50d428ee.png)

# Stockage

Workflow are stored in a json

## Template

`{
    "Name": string,
    "Elibility": [
        {
            "operator": string,
            "property": string,
            "comparison": string, 
            "value": string,
            "group": string
        }
    ],
    "Actions": [
        {
            "Target": string,
            "Method": string,
            "Value": string
        }
    ]
}`

Name : just a name that can be displayed to identify workflow associated

Eligibiliby : Array of conditions (property + comparison + value and group are mutually exclusive, you can add a line of a condition or a group of conditions not both)

Actions: Array of actions

### Example

Eligibilities
![image](https://user-images.githubusercontent.com/57393615/184916060-7e0da01d-635c-4d35-89cb-afc3b38b92b3.png)

Activities
![image](https://user-images.githubusercontent.com/57393615/184916098-9ce6ce98-a7bb-46c9-8a58-810e33b2d079.png)

Json
`{
    "Name": "WorkflowName",
    "Elibility": [
        {
            "operator": "",
            "property": "Status",
            "comparison": "Equals", 
            "value": "Packed"
        },
        {
            "operator": "AND",
            "property": "Type",
            "comparison": "In", 
            "value": "Delivery, Package"
        },
        {
            "operator": "AND",
            "group": [
                {
                "operator": "",
                "property": "Updated Date",
                "comparison": "Superior", 
                "value": "2022-08-01"
                },
                {
                    "operator": "OR",
                    "property": "SubType",
                    "comparison": "Equals", 
                    "value": "Web"
                }
            ]
        }
    ],
    "Actions": [
        {
            "Target": "Status",
            "Method": "Set",
            "Value": "Packed"
        },
        {
            "Target": "Workflow",
            "Method": "Run",
            "Value": "WM_ChildStatus"
        }
    ]
}`

