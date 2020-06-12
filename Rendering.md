## Fields defined in Bounce Atlas

Markers are used to mark a point on the map, makes it easy to notice and identify.

**markers** is an array of objects, each object containing :
* **location** **:** *(Type: Object{lat: point_lat, lon: point_lon})*
Latitude and longitude of the locations where marker is to placed.

* **iconurl** **:** *(Type: String)*
Url to the icon corresponding to marker

* **title** **:** *(Type: String)*
Title of the marker

* **subtext** **:** *(Type: String)*
More about the activity on that point

* **data** **:** *(Type: JSON Array of key-value pairs)*
This contains the additional information that is shown after clicking on the marker.
Value of key-value pair also supports HTML contents.

* **Example :**

**JSON showing markers content:**
```json 
"markers": [
      {
        "location": {
          "lat": 12.930701,
          "lon": 77.5431202
        },
        "iconUrl": "https://upload.bounce.bike/asset_safety_pictures/black.png",
        "title": "Report",
        "subtext": "Reported Event : BIKE DAMAGE AND PARTS THEFT",
        "cta": "",
        "data": {
          "Timestamp": "Feb 3, 2020 11:53:46 PM",
          "Location": "<b><a href='http://maps.google.com/?q=12.930701,77.5431202' target=\"_blank\">12.930701,77.543120</a></b>"
    }
  }
]
```
**Image showing markers displayed on screen:**

![](https://i.imgur.com/ZVMQaDK.png)



### 2. Events or Timeline:
Events or Timeline is List of Cards with specific styles and parameters. It can be used to represent list of events.

**events** is an array of objects, each object containing :

* **header :** *(Type: String)*
Title of the event

* **body :** *(Type: String)*
More about the activity of that event. Supports HTML content.

* **details :** *(Type: JSON Array of key-value pairs)*
This contains additional information to be shown.
Value of key-value pair supports HTML contents

* **time :** *(Type: Long)*
It specifies the order in list to be displayed in atlas
lower the time value, card goes to bottom of the list shown in atlas
higher the time value, card goes to top of the list shown in atlas


* **timeString :** *(Type: String)*
It is a string which is shown in top right corner of the event


* **Example :**
**JSON showing event parameters:** 

```json
"events": [
  {
    "header": "1 GoodTrip",
    "time": 1,
    "timeString": "Fri Jan 10 10:02:27 IST 2020",
    "body": "",
    "color": "#28a84c",
    "details": {
      "Time difference from previous event": "13188 minutes",
      "End Location": "<b><a href='http://maps.google.com/?q=12.847227,77.677826' target=\"_blank\">12.847227,77.677826</a></b>",
      "Distance": "0.015048372126878417Km",
      "End time": "Fri Jan 10 10:02:27 IST 2020",
      "Start time": "Fri Jan 10 09:56:39 IST 2020",
      "Start Location": "<b><a href='http://maps.google.com/?q=12.8472421,77.6777258' target=\"_blank\">12.847242,77.677726</a></b>"
    }
  }
]
```

**Image showing event when its displayed:** 

![](https://i.imgur.com/HprQ8Oz.png)


### 3. Paths:
Paths are the lines which connect different points on the map.
It can be used to represent movements of the bikes

**path** is an array of objects, each object containing:
* **points** **:** *(Type: JSON Array of Object{lat: point_lat, lon: point_lon})*
Array of latitude and longitude, specifying the needed path.

* **color :** *(Type: String)*
Hex of color of the path line

* **data** **:** *(Type: JSON Array of key-value pairs)*
This contains the information that is shown after clicking on the path line.
Value of key-value pair also supports HTML contents.

* **lineweight** **:** *(Type: String)*
This defines the weight(boldness) of the line.

**JSON showing path content**: 
```json 
"paths": [
  {
    "points": [
      {
        "lat": 12.93647,
        "lon": 77.60654
      },
      {
        "lat": 12.9348,
        "lon": 77.60974
      },
      {
        "lat": 12.93216,
        "lon": 77.61011
      },
      {
        "lat": 12.92527,
        "lon": 77.60875
      }
    ],
    "color": "red",
    "data": {
      "Booking Id": 2220857,
      "Est. Time": 3318.0,
      "Status": "completed",
      "Timeline": "<b><a href='#' onclick='showTimeline(\"/apis/booking/events\", 2220857, \"Bike Event Timeline - 2220857\");'>Events</a></b>",
      "User Id": 140620,
      "Trip Created At": "2020-02-12 15:03:42.395",
      "Trip Started At": "2020-02-12 15:04:17.09",
      "Est. Distance": 16348.0,
      "Est. Cost": 222.0
    }
  }
]
```

**Image showing a path line and infobox(data) when it is displayed**

![](https://i.imgur.com/srhpmHU.png)



### 4. Fences:
Fences are polygons which can be used to represent a region on map

**fences** is an array of objects, each object containing :


* **data :** (Type: JSON Array of key-value pairs)
This contains the information to be shown on clicking on the fence.
Value of key-value pair also supports HTML contents

* **points :** (Type: JSON Array of Object{lat: point_lat, lon: point_lon})
Latitude and longitude of the locations where marker is to placed.


* **fillColor :** (Type: String)
Hex of color of the fence

* **fillOpacity :** (Type: Double)
Opacity of Color of the fence

* **Example :**

**JSON showing fence parameters: **

```json
"fences": [
      {
        "points": [
          {
            "lat": 12.9417700595218,
            "lon": 77.5988063009201
          },
          {
            "lat": 12.9435537110075,
            "lon": 77.5982345443502
          },
          {
            "lat": 12.9439164657942,
            "lon": 77.5964353294142
          },
          {
            "lat": 12.9424955974494,
            "lon": 77.5952079022452
          },
          {
            "lat": 12.9407119766051,
            "lon": 77.5957796549167
          },
          {
            "lat": 12.9403491934642,
            "lon": 77.5975788386564
          },
          {
            "lat": 12.9417700595218,
            "lon": 77.5988063009201
          },
          {
            "lat": 12.9417700595218,
            "lon": 77.5988063009201
          }
        ],
        "color": "black",
        "fillColor": "#000",
        "fillOpacity": 0.5,
        "data": {
          "Events": "<b><a href='#' onclick='showTimeline(\"https://asset-safety-service.bounce.bike/timeline?token=53F494EC8925C8FFBB24951738147\", \"KA-03-AH-8949 d\", \"Timeline\", true);'>Show Timeline</a></b>",
          "Spot name": "8961892583bffff",
          "Spot Id": "9095"
        }
      }
    ]
```
**Image showing fence when its displayed: **

![](https://i.imgur.com/3hQgsoe.png)



### 5. Circles:
Circles can be used to represent a region on map

**circles** is an array of objects, each object containing :

* **data :** (Type: JSON Array of key-value pairs)
This contains the information to be shown on clicking on the fence.
Value of key-value pair also supports HTML contents


* **radius :** (Type: String)
Radius of circle

* **location :** (Type: Object{lat: point_lat, lon: point_lon})
Center of circle

* **fillColor :** (Type: String)
Hex of Color of the fence

* **fillOpacity :** (Type: Double)
Opacity of Color of the fence

* **Example :**

**JSON showing circle parameters: **
```json
"circles": [
  {
    "location": {
      "lat": 12.938837,
      "lon": 77.591446
    },
    "color": "blue",
    "fillColor": "#a2cff5",
    "radius": 20.0,
    "fillOpacity": 0.5,
    "data": {
      "Key": "Value",
      "Another Key": "Another Value",
      "Name": "Shop in Jayanagar"
    }
  }
]
```

**Image showing circle when its displayed: **

![](https://i.imgur.com/ogQQR4U.png)

The backend should return the atlas elements in this way :
```json
{
    "statusCode":200,
    "message":"SUCCESS",
    "errorReason":"",
    "data": {
        "markers": [ Markers Field Data],
        "paths": [ Paths Field Data ],
        "circles": [ Circles Field Data ],
        "fences": [ Fences Field Data ],
        "events": [ Events Field Data ]
    }
}
```