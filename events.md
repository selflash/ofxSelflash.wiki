### events/EventDispatcher ###
    EventDispatcher()
    ~EventDispatcher()
            
    template <class ListenerClass>
    void addEventListener(const string& type, ListenerClass* listener, void(ListenerClass::*listenerMethod)(Event& event), const bool& useCapture = false, const int& priority = 0)
        
    template <class ListenerClass>
    void removeEventListener(const string& type, ListenerClass* listener, void (ListenerClass::*listenerMethod)(Event& event))

    template <class ListenerClass>
    void removeEventListener(const string& type, void (ListenerClass::*listenerMethod)(Event& event))

    void removeEventListener(const string& type)

    template <class ListenerClass>
    void removeEventListener(const string& type, ListenerClass* listener)

    void removeAllEventListener()

    bool hasEventListener(const string& type)

    void dispatchEvent(Event* event)

### events/Event ###
    static string ADDED
    static string ADDED_TO_STAGE
    
    static string REMOVED
    static string REMOVED_FROM_STAGE
    
    //static string ACTIVATE
    //static string DEACTIVATE
    //static string CANCEL
    static string CHANGE
    static string CLOSE
    static string COMPLETE
    //static string CONNECT
    //static string ENTER_FRAME
    //static string FULLSCREEN
    //static string ID3
    static string INIT
    //static string MOUSE_LEAVE
    //static string OPEN
    //static string RENDER
    //static string RESIZE
    //static string SCROLL
    //static string SELECT
    //static string SOUND_COMPLETE
    //static string TAB_CHILDREN_CHANEG
    //static string TAB_ENABLED_CHANGE
    //static string TAB_INDEX_CHANGE
    //static string UNLOAD

	Event(string type)
	~Event()

	Event* clone()

	const string& type()

	//const string& data()

	void* currentTarget()
	void currentTarget(void* value)

	void* target()
	void target(void* value)

	void* listener()

	template <class T>
	T data()
        
### events/SoundEvent ###
    static string SOUND_UPDATE
    static string ON_BEAT
    static string ON_BACK_BEAT
    static string ON_4_BEAT
    static string ON_8_BEAT
    static string ON_16_BEAT
    
    static string ON_LEFT_BEAT
    static string ON_RIGHT_BEAT

	SoundEvent(string type)
	~SoundEvent()


### events/AnimationEvent ###
	static string POSITION_COMPLETE
	static string SIZE_COMPLETE
	static string SCALE_COMPLETE
	static string ROTATION_COMPLETE
	static string COLOR_COMPLETE

	AnimationEvent(string type)
	~AnimationEvent()

### events/FocusEvent ###
	static string FOCUS_IN
	static string FOCUS_OUT
	static string KEY_FOCUS_CHANGE
	static string MOUSE_FOCUS_CHANGE

	FocusEvent(string type)
	~FocusEvent()

### events/MouseEvent ###
	static string MOUSE_OVER
	static string MOUSE_OUT
	static string ROLL_OVER
	static string ROLL_OUT
	static string MOUSE_DOWN
	static string MOUSE_UP
	static string CLICK
	//static string DOUBLE_CLICK
	static string MOUSE_MOVE
	static string DRAGGING

	MouseEvent(string type)
	~MouseEvent()
	
	//Alt キーがアクティブになっているか
	//void altKey(bool value)
	// altKey()
	//マウスの主ボタンが押されているか
	//void buttonDown(bool value)
	//bool buttonDown()
	//Ctrl キーがアクティブになっているか
	//void ctrlKey(bool value)
	//bool ctrlKey()
	//Shift キーがアクティブになっているか
	//void shiftKey(bool value)
	//bool shiftKey()

	//イベントに関連する表示リストオブジェクトへの参照
	//void relatedObject(InteractiveObject* value)
	//InteractiveObject* relatedObject()

	//スプライトを基準とするイベント発生位置の水平座標
	float localX()
	//スプライトを基準とするイベント発生位置の垂直座標
	float localY()

	//グローバルステージ座標を基準とするイベント発生位置の水平座標
	float stageX()
	//グローバルステージ座標を基準とするイベント発生位置の垂直座標
	float stageY()

### events/KeyboardEvent ###
	static string KEY_DOWN
	static string KEY_UP
	static string KEY_PRESS
	static string KEY_RELEASE

	KeyboardEvent(string type)
	~KeyboardEvent()

	//押したキーまたは離したキーの文字コード値を含みます。
	//int charCode()
	//押したキーまたは離したキーのキーコード値です。
	int keyCode()

### events/SliderEvent ###
	static string CHANGE
	static string THUMB_DRAG
	static string THUMB_PRESS
	static string THUMB_RELEASE

	SliderEvent(string type)
	~SliderEvent()

	template <class T>
	T data()

### events/ButtonEvent ###

### events/RadioButtonEvent ###
	static string CHANGE
	
	RadioButtonEvent(string type)
	~RadioButtonEvent()

### events/NumberDialerEvent ###
    static string CHANGE

    NumberDialerEvent(string type)
    ~NumberDialerEvent()

    template <class T>
    T data() { return getProperty<T>("data") }

### events/RangeSliderEvent ###
    static string CHANGE
    static string THUMB_DRAG
    static string THUMB_PRESS
    static string THUMB_RELEASE

    RangeSliderEvent(string type)
    ~RangeSliderEvent()

    float minValue()
    float maxValue()
    float range()

### events/ColorSliderEvent ###
	static string CHANGE
	static string THUMB_DRAG
	static string THUMB_PRESS
	static string THUMB_RELEASE

	ColorSliderEvent(string type)
	~ColorSliderEvent()

	const int hexValue()

	//型を渡さなかったらintで処理される
	const int redValue()

	template <class T>
	const T redValue()

	//型を渡さなかったらintで処理される
	const int greenValue()
	
	template <class T>
	const T greenValue()

	//型を渡さなかったらintで処理される
	const int blueValue()
	
	template <class T>
	const T blueValue()

	//型を渡さなかったらintで処理される
	virtual const int alphaValue()

	template <class T>
	const T alphaValue()

### events/ColorPickerEvent ###
	static string CHANGE

	ColorPickerEvent(string type)
	~ColorPickerEvent()

### events/PadEvent ###
	static string CHANGE

	PadEvent(string type)
	~PadEvent()

	float xRatio()
	float yRatio()
	float xValue()
	float yValue()
	float zValue()

### events/JoystickEvent ###
	static string CHANGE
	static string UP
	static string DOWN
	static string LEFT
	static string RIGHT

	JoystickEvent(string type)
	~JoystickEvent()

	float xValue()
	float yValue()

### events/ComboBoxEvent ###
	static string CHANGE
	static string CLOSE
	static string ENTER
	static string ITEM_ROLL_OUT
	static string ITEM_ROLL_OVER
	static string OPEN
	static string SCROLL

    ComboBoxEvent(string type)

	template <class T>
	ComboBoxEvent(string type, T data)

	~ComboBoxEvent()

	const string& label()

	template <class T>
	T data()
