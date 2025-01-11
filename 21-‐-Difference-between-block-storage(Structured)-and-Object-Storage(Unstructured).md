## Difference between block storage(Structured) and Object Storage(Unstructured)


To create an alarm in Oracle Cloud Infrastructure (OCI) that triggers when the CPU or memory utilization exceeds 70% for an instance with 1 CPU and 1 GB of memory, follow these steps:

### Steps to Create an Alarm in OCI

1. **Log in to the OCI Console**:
   - Open the Oracle Cloud Infrastructure Console and log in with your credentials.

2. **Navigate to Monitoring**:
   - In the OCI Console, go to the "Observability & Management" section.
   - Click on "Monitoring".

3. **Create an Alarm**:
   - Click on "Alarms" in the left-hand menu.
   - Click on the "Create Alarm" button.

4. **Configure the Alarm for CPU Utilization**:
   - **Alarm Name**: Enter a name for the alarm, e.g., `CPUUtilizationAlarm`.
   - **Compartment**: Select the compartment where your instance is located.
   - **Metric Namespace**: Select `oci_computeagent` (this namespace contains metrics for compute instances).
   - **Metric Name**: Select `CpuUtilization`.
   - **Resource**: Select the specific instance you want to monitor.
   - **Statistic**: Select `Mean`.
   - **Interval**: Set the interval to `5 minutes`.
   - **Trigger Rule**: Set the condition to `Greater than` and the threshold to `70`.
   - **Trigger Delay**: Set the trigger delay to `5 minutes`.

5. **Set Notifications**:
   - **Destination**: Select an existing notification topic or create a new one to receive alerts.
   - **Message Format**: Choose the format for the notification message.

6. **Advanced Options** (Optional):
   - **Severity**: Set the severity level of the alarm (e.g., Critical, Warning).
   - **Repeat Notification**: Configure if you want to receive repeated notifications.

7. **Review and Create**:
   - Review the alarm configuration.
   - Click on the "Create Alarm" button to create the alarm.

8. **Repeat for Memory Utilization**:
   - Follow the same steps to create another alarm for memory utilization.
   - **Alarm Name**: Enter a name for the alarm, e.g., `MemoryUtilizationAlarm`.
   - **Metric Namespace**: Select `oci_computeagent`.
   - **Metric Name**: Select `MemoryUtilization`.
   - **Resource**: Select the specific instance you want to monitor.
   - **Statistic**: Select `Mean`.
   - **Interval**: Set the interval to `5 minutes`.
   - **Trigger Rule**: Set the condition to `Greater than` and the threshold to `70`.
   - **Trigger Delay**: Set the trigger delay to `5 minutes`.

### Example Configuration

Here is an example configuration for the CPU utilization alarm:

- **Alarm Name**: `CPUUtilizationAlarm`
- **Compartment**: `YourCompartment`
- **Metric Namespace**: `oci_computeagent`
- **Metric Name**: `CpuUtilization`
- **Resource**: `YourInstanceOCID`
- **Statistic**: `Mean`
- **Interval**: `5 minutes`
- **Trigger Rule**: `Greater than 70`
- **Trigger Delay**: `5 minutes`
- **Notification Topic**: `YourNotificationTopic`

And for the memory utilization alarm:

- **Alarm Name**: `MemoryUtilizationAlarm`
- **Compartment**: `YourCompartment`
- **Metric Namespace**: `oci_computeagent`
- **Metric Name**: `MemoryUtilization`
- **Resource**: `YourInstanceOCID`
- **Statistic**: `Mean`
- **Interval**: `5 minutes`
- **Trigger Rule**: `Greater than 70`
- **Trigger Delay**: `5 minutes`
- **Notification Topic**: `YourNotificationTopic`

### Summary

By following these steps, you can create alarms in OCI that monitor the CPU and memory utilization of your instance and trigger notifications when the utilization exceeds 70% for a duration of 5 minutes. This ensures that you are alerted to potential performance issues with your instance in a timely manner.