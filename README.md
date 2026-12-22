# POD-Connect
## **by SWEetPeas Co.**

---

A cross-platform campus mobile application developed for CEN 3031 (Software Engineering) to help students navigate campus resources, events, and schedules.

This repository is an archived and reorganized copy of the original project.

## My Contributions
- Built a cross-platform mobile application using React Native for finding and creating 50+ campus events and organizations.
- Developed reusable UI components and navigation, and application state management for core event management features like event filtering, RSVP, and club favoriting.
- Designed all core interfaces in Figma and added event sorting and dynamic headcounts using context state management.

## Credits
Originally built as a group project by:
- [Sydney Fung (@syd000)](https://github.com/syd000)
- [Areli Smith (@smithareli)](https://github.com/smithareli)
- [Jasmine Yang (@jy06210)](https://github.com/jy06210)
- [Estelle Paz (@estellepaz12)](https://github.com/estellepaz12)
- Originally hosted at [SWEetPeas-Co](https://github.com/SWEetPeas-Co/POD-Connect)

---

## **Objective**

Communities, clubs, and interest groups frequently struggle to keep track of their events and activities. Important information such as dates, locations, and attendance details can easily become scattered across emails, messaging platforms, or social media posts. This fragmentation makes it difficult for members to stay informed and participate in events.

The objective of this project is to develop a centralized event management platform that simplifies how organizations create, manage, and discover events. The application allows clubs to organize their activities in one accessible system while enabling users to browse events, RSVP, and stay updated.

The platform focuses on providing a clean and interactive user experience while supporting multiple user roles and a database-backed system. Rather than replicating a full commercial platform, the goal is to create a functional, scalable prototype that demonstrates how event management can be streamlined for communities and organizations.

---

## **Solution Overview**

This project addresses the challenge of disorganized event communication by creating a **club organizer application** that consolidates event information into a single platform.

The application allows organizations to:

- Create and manage clubs
- Organize events associated with those clubs
- Track event attendance and participation
- Provide a central location where users can easily discover upcoming events

By centralizing this information, the system reduces confusion and ensures that event details are consistently accessible to all members.

---

## **Project Vision**

**FOR** club organizers and community members  
**WHO** need a simple and effective way to manage and attend club events  

**THIS PRODUCT** is a club organization and event management application  

**THAT** allows organizers to easily create and advertise club events while enabling users to discover and explore events from clubs they are interested in  

**UNLIKE** social media platforms such as Instagram, where event posts can quickly become buried in feeds  

**OUR PRODUCT** organizes events in a structured, searchable, and convenient interface designed specifically for club activities.

---

## **Core Features**

- User authentication and login system
- Role-based access for organizers and members
- Club creation and management
- Event creation and editing
- Event discovery and browsing
- RSVP and attendance tracking
- Centralized database for storing clubs, users, and events
- Dynamic updates when events or club information change

---

## **Technology Stack**

- **Frontend:** React Native with Expo  
- **Backend:** Firebase and MongoDB
- **Database:** Centralized database for user, club, and event data  
- **Platform:** Mobile-first design with optional desktop support

---

## **How to Run the Project**

### 1. Navigate to the frontend folder

```bash
cd frontend
npm install
npm install firebase
npx expo start
