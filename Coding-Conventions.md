The following guidelines should be followed by all contributors seeking to add to the Solaris Skunk Werks code.

##Tabs
Tabs should be four spaces.

##Bracket Convention
Brackets should follow the convention below.

    public String ActualName() {
        return "Primitive Industrial Structure (Quad)";
    }

##JavaDoc
Although not followed in the past, future contributions should make use of properly entered JavaDoc.

    /**
     * Determines if this mech is a Super Heavy 'Mech (over 100 tons)
     * @return True if this Mech is SuperHeavy 
     */
    public boolean IsSuperheavy() {
        return SuperHeavy;
    }