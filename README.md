# Medical-Inventory-Automation-with-n8n

Medical Inventory Automation with n8n
Project Overview

This project demonstrates an automation system for managing medical inventory using n8n, an open-source workflow automation tool. The workflow automates essential processes such as real-time inventory tracking, automatic stock replenishment, and order management to ensure seamless operations in a medical store.

By automating these processes, this project helps reduce manual work, increase efficiency, and improve decision-making regarding inventory management. The workflow integrates with Airtable for storing inventory data, and email notifications are used to alert the team when stock levels are low or when new orders need to be placed.

Key Features

Real-time Inventory Tracking: Tracks inventory levels and updates in real time.

Automatic Stock Replenishment: Automatically places orders when stock levels fall below a predefined threshold.

Order Management: Manages orders, integrating with suppliers to ensure timely restocking.

Low Stock Alerts: Sends email alerts when stock falls below a certain level.

Data Analytics: Provides insights into stock trends, usage patterns, and order frequencies for better decision-making.

Technologies Used

n8n: For building and automating workflows.

Airtable: For storing and managing medical inventory data.

Email Notifications: For sending stock alerts via email.

Node.js: n8n runs on Node.js, and various n8n nodes are used for different integrations (Airtable, email, etc.).

Automation Triggers: Using time-based triggers and stock-level checks to automate actions like order placement and alerts.

How It Works

This automation workflow uses the following steps to manage medical inventory:

Track Inventory: The workflow regularly checks the inventory levels stored in Airtable.

Replenishment Logic: If stock for a particular product is low, the workflow triggers a purchase order to suppliers or adds the product to an order list.

Email Alerts: When inventory reaches a threshold, an email alert is sent to the store manager or relevant staff members.

Data Analytics: The workflow tracks usage patterns and provides insights to improve stock management and predict future needs.

Getting Started
1. Prerequisites

n8n installed on your machine or server.

Airtable account for managing the inventory data.

Email setup for sending notifications.

API keys for Airtable and email services.

2. Install n8n

To set up n8n, follow the official installation guide:

n8n Installation Guide

Local Installation:
npm install n8n -g
n8n start


Alternatively, you can set up n8n using Docker or use n8n Cloud.

3. Import the Workflow

Once n8n is set up:

Download the workflow JSON from this repository.

In your n8n instance, go to the workflow editor.

Click on Import and upload the downloaded workflow JSON.

4. Configure Airtable and Email

Airtable Integration:

Set up an Airtable account and create a base with a table for storing the inventory.

In the n8n editor, configure the Airtable node with your Airtable API key and connect it to the table.

Email Setup:

Set up an email integration using SMTP or services like Gmail, SendGrid, or Mailgun to send low-stock alerts.

In n8n, configure the Email node to connect with your email service provider.

5. Run the Workflow

After configuring the necessary nodes:

Save and activate the workflow.

Monitor the workflow for any alerts or issues.

Usage Instructions

Inventory Check: The workflow will run periodically (based on the trigger you set) to check stock levels.

Low Stock Notification: If stock is low for any product, an email alert will be triggered.

Replenishment Process: The workflow can be configured to automatically place an order or send a request to suppliers when stock is low.

Customization

You can customize this workflow based on your needs:

Thresholds: Modify the stock thresholds for alerts and replenishment.

Suppliers: Add your suppliers or modify the order management process.

Notification Methods: You can integrate other notification methods, such as Slack or SMS, instead of email.
