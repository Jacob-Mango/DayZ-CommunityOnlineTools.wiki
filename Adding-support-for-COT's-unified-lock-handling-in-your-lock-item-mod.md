Suppose your lock item code looks like this:
```cpp
class MyLock: ItemBase
{
	static const int MYLOCK_MINCODELENGTH = 4;
	static const int MYLOCK_MAXCODELENGTH = 6;

	protected string m_MyLock_Code;
	protected bool m_MyLock_IsLocked;

	void MyLock()
	{
		RegisterNetSyncVariableBool("m_MyLock_IsLocked");
	}

	bool MyLock_SetCode( string code, PLayerBase player )
	{
		if ( code.Length() < MYLOCK_MINCODELENGTH || code.Length() > MYLOCK_MAXCODELENGTH )
			return false;

		m_MyLock_Code = code;
		MyLock_SetLocked( code != "" );
		return true;
	}

	string MyLock_GetCode()
	{
		return m_MyLock_Code;
	}

	bool MyLock_SetLocked( bool locked )
	{
		if ( !m_MyLock_Code )
			return false;

		m_MyLock_IsLocked = locked;
		SetSynchDirty();
		return true;
	}

	bool MyLock_IsLocked()
	{
		return m_MyLock_IsLocked;
	}
}
```

Then to add support for Community Online Tools, simply override the following COT methods on the lock item:

```cpp
#ifdef COT_UNIFIED_LOCKING
modded class MyLock
{
	override bool COT_IsLock()
	{
		return true;
	}

	override bool COT_CanInteract()
	{
		return true;  //! If the lock item has a condition for interaction, e.g. a battery with energy, add that check here
	}

	//! returns whether code was set
	override bool COT_SetCode( string code, PlayerBase player = null )
	{
		bool ret = MyLock_SetCode( code, player );  //! Call the method thats sets the code here

		if ( ret && code )
			COT_CloseHierarchyRoot();  //! Automatically closes the hierarchy root when setting a code

		return ret;
	}

	override bool COT_HasCode()
	{
		return MyLock_GetCode() != "";  //! Call the method that checks if the lock has a code here
	}

	override string COT_GetCode()
	{
		return MyLock_GetCode();  //! Call the method that returns the lock code here
	}

	override int COT_GetMinCodeLength()
	{
		return MyLock.MYLOCK_MINCODELENGTH;
	}

	override int COT_GetMaxCodeLength()
	{
		return MyLock.MYLOCK_MAXCODELENGTH;
	}

	//! returns whether lock state was changed
	override bool COT_SetLockState( bool locked )
	{
		if ( !super.COT_SetLockState( locked ) )  //! Always call super
			return false;

		return MyLock_SetLocked( locked );  //! Call the method that sets the lock state here
	}

	override bool COT_IsLocked()
	{
		return MyLock_IsLocked();
	}

	override bool COT_CanSetCode()
	{
		return true;
	}

	//! returns whether code was reset
	override bool COT_ResetCode()
	{
		return MyLock_SetCode( "" );  //! Call the method that resets the code here
	}
}
#endif
```