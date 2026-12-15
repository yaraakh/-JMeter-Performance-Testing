# DemoBlaze – Performance Testing Project

## Project Overview

This project focuses on performance testing of the DemoBlaze web application using Apache JMeter 5.6.3.

The objective is to evaluate application performance under different load conditions and analyze response times and system behavior.

## Tools & Technologies

- Apache JMeter 5.6.3
- Java
- HTTP Request Sampler
- Thread Group
- HTTP Header Manager
- JMeter Listeners
- Non-GUI Test Execution

## Test Plan

The JMeter test plan includes HTTP requests configured to simulate interactions with the DemoBlaze application.

## Performance Testing Objectives

- Evaluate response times.
- Monitor throughput.
- Measure error percentage.
- Analyze application behavior under load.
- Identify potential performance issues.

## Project Structure

```text
JMeter-Performance-Testing/
│
├── TestPlans/
│   └── demo.jmx
│
├── TestData/
│
├── Reports/
│
├── Screenshots/
│
├── README.md
└── .gitignore
```

## Test Execution

The test plan can be executed in Non-GUI mode:

```bash
jmeter -n -t "TestPlans/demo.jmx" -l "Reports/Non_GUI_Test.jtl"
```

## Test Results

Performance reports and execution evidence will be added to the Reports and Screenshots directories.

## Author

Software QA Engineer | Performance Testing | API Testing