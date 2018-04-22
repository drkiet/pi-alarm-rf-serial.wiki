# Introduction
This is an open-source project on using Raspberry Pi & RF Transmitter/Receiver to build a simple alarm application for a home. It uses the following technologies:
- Raspberry Pi (zero & other models)
- Wireless sensors using RF & WiFi for the home.
- Go language
- Container technology via using Docker images
- Openshift (application of Kubernetes) container orchestration
- RESTful APIs
- Microservices architecture framework
- Event sourcing architecture
## Aims for this project:
Writing software is a complex endeavor. Regardless how simple a useful application is, it almost always involve many people to develop, maintain and sustain the project. It is therefore critical that whatever the process the people in the project use, it should be kept as simple as possible so that valuable time can be used for new and useful innovations. Thus, the product must be:
- simple for a programmer to work on.
- simple for an end-user (homeowner in this case) to use (aesthetic)
- simple for an administrator to operate - we like the idea of `you build it, you run it` attitude. In other words, `eat your own dog food` metaphor should be in the programmer's mind at all time.

# Application features:
This alarm application is called PI Alarm RF Serial because it was initiated from a simple idea of building an affordable alarm application for home use. The idea comes from a small project located in Canada called Private Eye Pi at [http://projects.privateeyepi.com/](http://projects.privateeyepi.com/). Actually, we are purchasing materials/equipment from their website. Their application was written mainly in Python language while ours Go language. We try to keep this application simple as well. Proposed features were:
- Manage multiple zones
- email/text notification
- arm/disarm with perimeter protection

