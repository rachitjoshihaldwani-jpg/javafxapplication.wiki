
# INTRODUCTION

JavaFX is a Java-based framework used to create modern graphical user interfaces and rich desktop applications. It provides components such as stages, scenes, buttons, labels, layouts, and other UI controls.

If you are new to JavaFX, creating a simple application is a good way to understand how its basic components work.

**Basic Structure of a JavaFX Application**

A [JavaFX Application](https://www.tpointtech.com/first-javafx-application) generally extends the Application class and overrides its start() method.

The basic flow is:

JavaFX Application
       ↓
     Stage
       ↓
     Scene
       ↓
     UI Controls

Application — The main class of the JavaFX application.

Stage — Represents the main application window.

Scene — Holds the user interface elements.

Nodes/Controls — Components such as buttons, labels, and text fields.

**Simple JavaFX Example**

Here is a basic JavaFX application that displays a welcome message:

import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;

public class FirstJavaFXApp extends Application {

    @Override
    public void start(Stage stage) {

        Label label = new Label("Hello, JavaFX!");

        StackPane root = new StackPane(label);

        Scene scene = new Scene(root, 400, 250);

        stage.setTitle("My First JavaFX Application");
        stage.setScene(scene);
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}

**How It Works**

The Application class provides the foundation for a JavaFX application.

public class FirstJavaFXApp extends Application

The start() method is the main entry point for creating the user interface:

@Override
public void start(Stage stage)

A Label is then created:

Label label = new Label("Hello, JavaFX!");

The label is placed inside a StackPane:

StackPane root = new StackPane(label);

Next, a Scene is created:

Scene scene = new Scene(root, 400, 250);

Finally, the scene is placed on the stage and displayed:

stage.setScene(scene);
stage.show();

The launch() method starts the JavaFX application:

launch(args);

**Why Learn JavaFX?**

JavaFX is useful for learning how Java applications can create graphical interfaces. It supports layouts, controls, styling, graphics, animation, media, and event handling.

A simple first application also helps you understand the relationship between the Stage, Scene, and UI controls, which are fundamental concepts in JavaFX.

**Conclusion**

Creating a first JavaFX application is straightforward once you understand its basic structure. By extending Application, creating a Scene, adding UI controls, and displaying the Stage, you can build the foundation for more advanced JavaFX applications.

You can explore more Java and JavaFX tutorials and examples on TPointTech.

