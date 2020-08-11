Extending RBDL-Models
=====================

When visualizing RBDL-Models you might not just be interested in seeing what the model looks like in its current configuration. Typically you might have computed some other data such as an animation, or you have some force/torque data. Instead of adding all of the code needed to display this extra data to the ```RBDLModelWrapper``` class we can extend it by creating a subclass of the ```WrapperExtention```. It has functions which enable it to interact with the model in such a way to make it easy to display new data.

#### WrapperExtention
```cpp
/* This class provides an abstact base for adding data to a loaded model, such as (Animations, Forces, etc.).
 */
class WrapperExtention {
	protected:
		RBDLModelWrapper* model_parent;

	public:
		WrapperExtention();

		void setModelParent(RBDLModelWrapper* model);

		//needs to be implemented by every extention
		virtual std::string getExtentionName() = 0;
		virtual void update(float current_time) = 0; 

		//optional implementetion, default does nothing
		virtual Qt3DCore::QEntity* getVisual();
		virtual void exportData();
};
```

## Creating a new Extension

This is pretty straight forward you just need to subclass the ```WrapperExtention``` class and implement the two pure virtual functions. Then we can add it a model by calling the ```void addExtention(WrapperExtention* ext);``` function of model we are interested in extending.

```cpp
class ExampleExtension : public WrapperExtention {
    private:
        // ... all private variables holding extension data
    public:
        // ... public functions to setup extension data

        // return extension name MUST be UNIQUE for every extension
        std::string getExtentionName() {
            return "Example";
        }

        // this function always gets called by the model when the current_time changes
        void update(float current_time) {
            // ... caluculate or read data for current frame and update visual components accordingly
        }
}

...

ExampleExtension* ext = new ExampleExtension;

// setup extension data here

model->addExtension(ext);

...
```

More Todo