# Billing address Flow Json
`{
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
        "First_Name": {
          "__example__": "Example",
          "type": "string"
        },
        "Last_Name": {
          "__example__": "Example",
          "type": "string"
        },
        "Email": {
          "__example__": "Example",
          "type": "string"
        }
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
`
# Shipping Flow Json

`{
  "screens": [
    {
      "data": {},
      "id": "RECOMMEND",
      "layout": {
        "children": [
          {
            "children": [
              {
                "text": "We 'll use this email to send your details and updates about your orders",
                "type": "TextCaption"
              },
              {
                "input-type": "text",
                "label": "First Name",
                "name": "First_Name_ff875d",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "Last Name",
                "name": "Last_Name_0eff83",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "Email",
                "name": "Email_b10d9e",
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
                    "First_Name": "${form.First_Name_ff875d}",
                    "Last_Name": "${form.Last_Name_0eff83}",
                    "Email": "${form.Email_b10d9e}"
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
        "First_Name": {
          "__example__": "Example",
          "type": "string"
        },
        "Last_Name": {
          "__example__": "Example",
          "type": "string"
        },
        "Email": {
          "__example__": "Example",
          "type": "string"
        }
      },
      "id": "RATE",
      "layout": {
        "children": [
          {
            "children": [
              {
                "input-type": "text",
                "label": "House No&Street Name",
                "name": "Shipping_Address_1_490894",
                "required": true,
                "type": "TextInput",
                "helper-text": "House number, building name, street"
              },
              {
                "input-type": "text",
                "label": "Apartment,suite etc",
                "name": "Shipping_Address_2_959dd2",
                "required": true,
                "type": "TextInput",
                "helper-text": "Apartment / flat / suite / landmark / floor"
              },
              {
                "input-type": "text",
                "label": "Pin",
                "name": "Pin_d81db5",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "City",
                "name": "City_23b388",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "State",
                "name": "State_3f397b",
                "required": true,
                "type": "TextInput"
              },
              {
                "input-type": "text",
                "label": "Country",
                "name": "Country_a79d00",
                "required": true,
                "type": "TextInput"
              },
              {
                "data-source": [
                  {
                    "id": "0_Yes",
                    "title": "Yes"
                  },
                  {
                    "id": "1_No",
                    "title": "No"
                  }
                ],
                "label": "Same as billing address?",
                "name": "Same_as_billing_address_71e453",
                "required": true,
                "type": "RadioButtonsGroup"
              },
              {
                "label": "Done",
                "on-click-action": {
                  "name": "complete",
                  "payload": {
                    "HouseNo & Street Name": "${form.Shipping_Address_1_490894}",
                    "Apartment,suite etc": "${form.Shipping_Address_2_959dd2}",
                    "Pin": "${form.Pin_d81db5}",
                    "City": "${form.City_23b388}",
                    "State": "${form.State_3f397b}",
                    "Country": "${form.Country_a79d00}",
                    "Same_as_billing_address": "${form.Same_as_billing_address_71e453}",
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
      "title": "Shipping Address"
    }
  ],
  "version": "7.3"
}
`
