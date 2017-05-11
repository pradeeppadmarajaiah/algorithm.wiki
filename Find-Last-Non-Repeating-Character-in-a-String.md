### Algorithm

* Construct a Linked Hashmap
  * with key as each character of a string, value as a boolean
  * If the map contains key more than one time set the value to false.

* Loop through the entry of the constructed Hashmap
  * check if the key contains value as a true. 
  * Assign it a variable to get the last character. (To get the first character, just add the break inside the loop)
  * Print it.

**Running sample**

public class LastNonRepeatingCharacter {

	public static void main(String args[]) {
		String name = "pradeep";
		char lastCharacter = 0;
		Map<Character, Boolean> values = new LinkedHashMap<>();

		for (char character : name.toCharArray())
			values.put(character, values.containsKey(character) ? false : true);

		for (Entry<Character, Boolean> entry : values.entrySet()) {
			if (entry.getValue() == true) {
				lastCharacter = entry.getKey();
			}
		}
		System.out.println("Last character is : " + lastCharacter);
	}

}

**Refer **

Last Non-Repeating character: 
https://github.com/pradeeppadmarajaiah/algorithm/blob/master/src/com/bit_i_know/algo/LastNonRepeatingCharacter.java

First Non-Repeating character: 
https://github.com/pradeeppadmarajaiah/algorithm/blob/master/src/com/bit_i_know/algo/FirstNonRepeatingCharacter.java


