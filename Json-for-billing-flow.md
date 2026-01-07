#  Billing address Flow Json
```
{
  "screens": [
    {
      "data": {},
      "id": "RECOMMEND",
      "layout": {
        "children": [
          {
            "children": [
              {
                "text": "We'll use this email to send you details and updates about your order",
                "type": "TextCaption"
              },
              {
                "input-type": "text",
                "label": "First Name",
                "name": "First_Name_bb2402",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "Last Name",
                "name": "Last_Name_511196",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "Email",
                "name": "Email_64a5de",
                "required": true,
                "type": "TextInput"
              },
              {
                "label": "Continue",
                "on-click-action": {
                  "name": "navigate",
                  "next": {
                    "name": "RATE",
                    "type": "screen"
                  },
                  "payload": {
                    "First_Name": "${form.First_Name_bb2402}",
                    "Last_Name": "${form.Last_Name_511196}",
                    "Email": "${form.Email_64a5de}"
                  }
                },
                "type": "Footer"
              }
            ],
            "name": "flow_path",
            "type": "Form"
          }
        ],
        "type": "SingleColumnLayout"
      },
      "title": "Contact Information"
    },
    {
      "data": {
        "First_Name": { "__example__": "Example", "type": "string" },
        "Last_Name": { "__example__": "Example", "type": "string" },
        "Email": { "__example__": "Example", "type": "string" }
      },
      "id": "RATE",
      "layout": {
        "children": [
          {
            "children": [
              {
                "input-type": "text",
                "label": "House No&Street Name",
                "name": "Billing_Address_1_10d3dc",
                "required": true,
                "type": "TextInput",
                "helper-text": "House number, building name, street"
              },
              {
                "input-type": "text",
                "label": "Apartment,suite etc",
                "name": "Billing_Address_2_e46a95",
                "required": true,
                "type": "TextInput",
                "helper-text": "Apartment / flat / suite / landmark / floor"
              },
              {
                "input-type": "text",
                "label": "Pin",
                "name": "Pin_13ff8b",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "City",
                "name": "City_9f7500",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "State",
                "name": "State_d8aa97",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "Country",
                "name": "Country_49cefd",
                "required": true,
                "type": "TextInput"
              },
              {
                "label": "Done",
                "on-click-action": {
                  "name": "complete",
                  "payload": {
                    "HouseNo &StreetName": "${form.Billing_Address_1_10d3dc}",
                    "Apartment,suite etc": "${form.Billing_Address_2_e46a95}",
                    "Pin": "${form.Pin_13ff8b}",
                    "City": "${form.City_9f7500}",
                    "State": "${form.State_d8aa97}",
                    "Country": "${form.Country_49cefd}",
                    "First_Name": "${data.First_Name}",
                    "Last_Name": "${data.Last_Name}",
                    "Email": "${data.Email}"
                  }
                },
                "type": "Footer"
              }
            ],
            "name": "flow_path",
            "type": "Form"
          }
        ],
        "type": "SingleColumnLayout"
      },
      "terminal": true,
      "title": "Billing Address"
    }
  ],
  "version": "7.3"
}



