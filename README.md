# AI-Powered Smart School Safety and Performance Monitoring System

This project is a Laravel-based school management and safety monitoring platform that combines a modern admin dashboard with AI-driven audio threat detection. It is designed for schools that want to monitor student performance, attendance, and real-time safety events from a single system.

## Overview

The system provides:

- A centralized admin dashboard for school operations
- Attendance, homework, and performance management modules
- Audio-based threat detection for suspicious or unsafe sound events
- Optional combined audio and video threat monitoring
- Alerting support for critical incidents

## Main Features

### Dashboard
- School overview statistics and management panels
- Quick access to core modules such as attendance, homework, and performance
- Role-based access for administrators and other school users

### Audio Threat Detection
- Live audio analysis through a connected detection service
- Noise calibration and session-based monitoring
- Threat classification for suspicious audio events
- Support for real-time status checks and alert processing

### Combined Safety Monitoring
- Audio and video threat detection can be used together for stronger safety monitoring
- Classroom IoT device configuration for camera and microphone endpoints
- Alert generation for high-risk incidents

## Technology Stack

- PHP 8.2
- Laravel 12
- Blade templates
- Bootstrap and Vite
- MySQL/SQLite-compatible database support
- Optional AI backend service for audio and video threat analysis

## Project Structure

- app/ - Laravel application logic, controllers, models, and services
- resources/views/ - Blade UI templates for the dashboard and management pages
- resources/js/ - Frontend JavaScript for dashboard and threat monitoring modules
- routes/ - Web routes for admin and user pages
- config/ - Application and service configuration
- database/ - Migrations and seeders

## Requirements

Before running the project, make sure you have:

- PHP 8.2 or newer
- Composer
- Node.js and npm
- A database configured in the environment

## Installation

1. Clone the repository
   ```bash
   git clone <repository-url>
   cd AI-Powered-Smart-School-Safety-and-Performance-Monitoring-SysTem
   ```

2. Install PHP dependencies
   ```bash
   composer install
   ```

3. Install frontend dependencies
   ```bash
   npm install
   ```

4. Create the environment file
   ```bash
   cp .env.example .env
   ```

5. Generate the application key
   ```bash
   php artisan key:generate
   ```

6. Run database migrations
   ```bash
   php artisan migrate
   ```

7. Start the frontend build tools
   ```bash
   npm run dev
   ```

8. Start the Laravel application
   ```bash
   php artisan serve
   ```

## Audio Threat Detection Setup

The audio threat module expects the detection API to be available at the configured service URL. The default configuration is defined in the application service settings and uses:

- Audio threat API: http://127.0.0.1:5002

If you are using the AI detection backend, make sure it is running before using the audio monitoring features.

## Main Routes

- Admin dashboard: /admin/dashboard
- Audio threat dashboard: /admin/audio-threat
- Combined audio/video threat dashboard: /admin/audio-video-threat

## Notes

- The dashboard provides the main control center for school monitoring
- Audio-based threat detection is a core safety feature and depends on the connected AI detection backend
- The system can be extended with additional safety, performance, and reporting features
