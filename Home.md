Welcome to the Hello-World wiki!
package com.shop;

public class Android extends Mobile
{
	String type;
	String name;
	double price;
	String battery;
	String cammera;
	String Mp3;
	float Androidversion;
	int SimSlots;
	
	@Override
	public String toString() {
		return "Android [type=" + type + ", name=" + name + ", price=" + price + ", battery=" + battery + ", cammera="
				+ cammera + ", Mp3=" + Mp3 + ", Androidversion=" + Androidversion + ", SimSlots=" + SimSlots + "]";
	}

	public Android(String type, String name, double price, String battery, String cammera, String Mp3,
			float Androidversion, int SimSlots) 
	{
		
		this.type = type;
		this.name = name;
		this.price = price;
		this.battery = battery;
		this.cammera = cammera;
		this.Mp3 = Mp3;
		this.Androidversion =Androidversion;
		this.SimSlots = SimSlots;
	}
	
	public void SelectMobiile()
	{
		
		
	}
	
	
	
	

	
	
}
