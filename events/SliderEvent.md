### events/SliderEvent ###
	static string CHANGE
	static string THUMB_DRAG
	static string THUMB_PRESS
	static string THUMB_RELEASE

	SliderEvent(string type)
	~SliderEvent()

	template <class T>
	T data()