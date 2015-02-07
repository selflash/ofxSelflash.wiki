### core/Object ###
            virtual bool debug();
            virtual void debug(bool value);
            
            virtual int typeID();
            
            virtual int no();
            virtual void no(int value);

            //--------------------------------------------------------------
            //
            bool getBoolProperty(string propertyName) {
                return _boolProperties[propertyName];
            }
            void setBoolProperty(string propertyName, bool value) {
                _boolProperties[propertyName] = value;
            }
        
            //--------------------------------------------------------------
            //
            string getStringProperty(string propertyName) {
                return _stringProperties[propertyName];
            }
            void setStringProperty(string propertyName, string value) {
                _stringProperties[propertyName] = value;
            }
        
            //--------------------------------------------------------------
            //
            int getIntProperty(string propertyName) {
                return _intProperties[propertyName];
            }
            void setIntProperty(string propertyName, int value) {
                _intProperties[propertyName] = value;
            }
        
            //--------------------------------------------------------------
            //
            float getFloatProperty(string propertyName) {
                return _floatProperties[propertyName];
            }
            void setFloatProperty(string propertyName, float value) {
                _floatProperties[propertyName] = value;
            }
        
            //--------------------------------------------------------------
            //
            double getDoubleProperty(string propertyName) {
                return _doubleProperties[propertyName];
            }
            void setDoubleProperty(string propertyName, double value) {
                _doubleProperties[propertyName] = value;
            }
        
            //--------------------------------------------------------------
            //
            template <class T>
            T& getProperty(string propertyName) {
//                cout << propertyName << ", " << *static_cast<T*>(_properties[propertyName]) << endl;
//                cout << propertyName << ", " << *static_cast<T*>(_properties[propertyName].get()) << endl;
                
                return *static_cast<T*>(_properties[propertyName].get());
            }
            //--------------------------------------------------------------
            //
            template <class T>
            void setProperty(string propertyName, const T* value) {
                _properties[propertyName] = shared_ptr<T>(new T(*value));
//                cout << "[Object]setProperty1(" << propertyName << ", " << *static_cast<T*>(_properties[propertyName].get()) << ")" << endl;
            }
            //--------------------------------------------------------------
            //
            template <class T>
            void setProperty(string propertyName, const T& value) {
                _properties[propertyName] = shared_ptr<T>(new T(value));

//                cout << "[Object]setProperty2(" << propertyName << ", " << *static_cast<T*>(_properties[propertyName].get()) << ")" << endl;
            }