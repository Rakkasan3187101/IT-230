# IT 230: Software Development with C#.NET

This repository contains my portfolio artifacts for **IT 230 (Software Development with C#.NET)** at Southern New Hampshire University. Included are the completed Word documents for **Final Project Part I (Console Application)** and **Final Project Part II (WPF Application)**, featuring source code and output screenshots.

---

## Module Eight Journal Reflection

### 1. Application Requirements, Goals, and User Needs
The goal of this project was to design, implement, and modify C#/.NET applications based on formal software requirement documentation—first as a Console application and then as a Windows Presentation Foundation (WPF) desktop application. The application was built to give users a reliable, structured way to interact with core program data, execute calculations or record management tasks accurately, and receive clear, immediate feedback. By enforcing strict adherence to the requirements document, the application directly addresses the user's need for a dependable, easy-to-follow tool that minimizes input errors and streamlines their workflow.

### 2. What Went Particularly Well
I was especially successful at translating written software requirements into clean, modular, and maintainable C# code. I kept the underlying business logic well-separated from the user interface logic, which made it much easier to transition from the Console application in Part I to the WPF graphical interface in Part II without having to rewrite core functionality from scratch. Additionally, I ensured all required outputs were thoroughly tested and documented with clear screenshots and well-commented source code.

### 3. Console vs. WPF Application Design
* **Comparing the Designs:** The Console application relies on a sequential, text-based workflow where users interact strictly through keyboard prompts and typed commands in a single terminal window. In contrast, the WPF application uses an event-driven, graphical user interface (GUI) built with XAML, allowing users to view information simultaneously, click controls in any order, and interact with the application visually.
* **Key Screens & Features:** The Console app required clear menu prompts, structured text output, and input validation loops to keep the user on track. The WPF app required organized layout panels, clearly labeled input fields, interactive buttons, and dedicated display areas (such as list boxes, text blocks, or data grids) so users could view and manipulate data effortlessly.
* **User-Centered Design:** Both designs prioritized clarity and error prevention. In the Console version, explicit instructions prevented formatting mistakes; in the WPF version, intuitive visual hierarchy, logical tab ordering, and disabled/validated controls guided users naturally. These choices succeeded because they reduced cognitive load and made the application immediately usable without requiring a manual.

### 4. Coding and Debugging Strategies
My approach started with breaking the software requirements into small, manageable milestones—building and verifying one method or feature at a time before moving on. When debugging, I relied heavily on Visual Studio's built-in tools: setting breakpoints, stepping through execution line by line (`F10`/`F11`), inspecting variable states in the Watch and Locals windows, and using `try-catch` blocks to catch and diagnose edge-case exceptions. Moving forward, these exact habits—incremental development, targeted breakpoint debugging, and defensive error handling—will be essential for building scalable, production-ready software in future coursework and professional environments.

### 5. Overcoming Challenges with Innovation
One of the biggest challenges in the full development lifecycle was bridging the gap between the linear flow of the Console application and the event-driven nature of WPF. Adapting static procedural prompts into responsive UI event handlers required rethinking how data state is stored, updated, and displayed when a user triggers actions out of sequence. To solve this cleanly, I centralized state updates and added structured input validation at the UI boundary before passing data into the core logic, preventing invalid states and keeping both the interface and underlying data consistently synchronized.
