# Echoport
Echoport is a small React project that plugs in a ready-made chat UI so you can get a clean messaging experience running without building every chat screen from zero.

## What problem this solves
Building chat is not only “send a message”. You end up spending days on things like:
- conversation list screens
- message bubbles, timestamps, attachments
- typing indicators and read receipts
- keeping messages updated in real time
- handling edge cases when users refresh, switch chats, or lose connection

Echoport is meant to save that time. It gives you a working chat interface quickly, so you can focus on your actual product features.

## What you can do with it
- Show an inbox style conversations list
- Open a conversation and see the message thread
- Send and receive messages in real time
- Use a polished chat UI as a base, then customize styles and layout later

## Main features
- Complete chat UI out of the box (inbox, messages, composer)
- Real-time updates handled by the chat service layer
- Simple configuration using environment variables
- Easy to extend, add your own pages, route guards, theme changes, and custom components

## Tech used
- React (web)
- Node.js tooling (npm)
- CometChat React UI Kit and CometChat SDK for chat UI and messaging capabilities

## Prerequisites
- Node.js 18+ recommended
- npm (comes with Node)
- A CometChat account with app credentials:
  - App ID
  - Region
  - Auth Key
- Optional: test users created in your CometChat dashboard

## Add environment variables
- REACT_APP_COMETCHAT_APP_ID=your_app_id
- REACT_APP_COMETCHAT_REGION=your_region
- REACT_APP_COMETCHAT_AUTH_KEY=your_auth_key

## Start the app
- npm start
- npm run dev

