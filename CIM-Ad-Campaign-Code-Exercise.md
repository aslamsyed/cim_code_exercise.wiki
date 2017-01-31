Welcome to the cim_code_exercise wiki!

Technologies used: Java, REST, Spring Boot, MongoDB, Cloud

Overview: This is a spring boot application deployed in AWS which talks to Mongo DB in the cloud environment and exposes the REST end points. 

# Hardware:
### AWS EC2 Instance is used to deploy the Spring Boot application.
### Mongo Lab Cloud Instance has been used to store the data
### Mongo Database Details: 
Note: You need mongo client to connect to mongo db cloud using below command.

`mongo ds137729.mlab.com:37729/cim -u cim_user -p cim_password`


# REST End Points:
## Post Ad Campaign API 
http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/ad      `(Can't create multiple ads using same partnerId)`

http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/ad?multiple=true   `(Can create multiple ads using same partnerId)`
#### Method: POST
#### Description: Ad will be active based on the duration in seconds we passed in request body. For eg: If we pass "duration":10 in request that means the ad will be active only for 10 seconds
#### Request Body:
{
"partner_id" : "100",
"ad_content": "Xfinity Home Security Advertisement",
"duration" : 360000
}
### Response:
{
  "message": "Ad created successfully",
  "status": "1",
  "ad": {
    "id": "589013f2cfd7422b5ebebaf8",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "Xfinity Home Security Advertisement",
    "sessionToken": 1485837298256,
    "status": null
  }
}

## GET All Ads by PartnerId API 
http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/ads/100     `(Return all the ads for the partnerId)`
#### Method: GET
#### Response:[
  {
    "id": "58901355cfd7422b5ebebaf7",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "ADT Home Security Advertisement",
    "status": null
  },
  {
    "id": "589013f2cfd7422b5ebebaf8",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "Xfinity Home Security Advertisement",
    "status": null
  }
]

## GET Active Ads By PartnerId API 
http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/active/ads/100     `(Return all the ads for the partner Id)`
#### Method: GET
#### Response:[
  {
    "id": "58901355cfd7422b5ebebaf7",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "ADT Home Security Advertisement",
    "status": null
  },
  {
    "id": "589013f2cfd7422b5ebebaf8",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "Xfinity Home Security Advertisement",
    "status": null
  }
]

## GET All Ads API 
http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/ads/all     `(Return all the ads in the database)`
#### Method: GET
#### Response:[
  {
    "id": "58901355cfd7422b5ebebaf7",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "ADT Home Security Advertisement",
    "status": null
  },
  {
    "id": "589013f2cfd7422b5ebebaf8",
    "partner_id": "100",
    "duration": 360000,
    "ad_content": "Xfinity Home Security Advertisement",
    "status": null
  }
]