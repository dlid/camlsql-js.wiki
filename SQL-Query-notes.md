This is just a little reminder page to list SQL query possibilities and what should work.

## SQL Query #001

1. `SELECT * FROM List WHERE Field1 = ? AND Field2 = ?`, `['Value 1', 'Value 2']`
2. `SELECT * FROM List WHERE ( Field1 = ? AND Field2 = ? )`, `['Value 1', 'Value 2']`
3. `SELECT * FROM List WHERE ( Field1 = ? AND Field2 = ? )`, `['Value 1', 'Value 2']`

```
<View>
    <Query>
        <Where>
            <And>
                <Eq>
                    <FieldRef Name="Field1" />
                    <Value Type="Text">Value 1</Value>
                </Eq>
                <Eq>
                    <FieldRef Name="Field2" />
                    <Value Type="Text">Value 2</Value>
                </Eq>
            </And>
        </Where>
    </Query>
</View>
```

## SQL Query #002

1. `SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?) OR Field2 = ?`, `['Value 1', 'Value 2', 'Value 3']`
2. `SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?) OR (Field2 = ?)`, `['Value 1', 'Value 2', 'Value 3']`
3. `SELECT * FROM List WHERE ((Field1 = ? AND Field2 = ?)) OR (Field2 = ?)`, `['Value 1', 'Value 2', 'Value 3']`
4. `SELECT * FROM List WHERE ((Field1 = ? AND Field2 = ?)) OR ((Field2 = ?) )`, `['Value 1', 'Value 2', 'Value 3']`

```
<View>
    <Query>
        <Where>
            <Or>
                <And>
                    <Eq>
                        <FieldRef Name="Field1" />
                        <Value Type="Text">Value 1</Value>
                    </Eq>
                    <Eq>
                        <FieldRef Name="Field2" />
                        <Value Type="Text">Value 2</Value>
                    </Eq>
                </And>
                <Eq>
                    <FieldRef Name="Field2" />
                    <Value Type="Text">Value 3</Value>
                </Eq>
            </Or>
        </Where>
    </Query>
</View>
```

## SQL Query #003

1. "`SELECT * FROM List WHERE Field1 = ? AND Field2 = ? OR (Field2 = ?)`", `['Value 1', 'Value 2', 'Value 3']`
2. "`SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?) OR (Field2 = ?)`", `['Value 1', 'Value 2', 'Value 3']`

```
<View>
    <Query>
        <Where>
            <Or>
                <And>
                    <Eq>
                        <FieldRef Name="Field1" />
                        <Value Type="Text">Value 1</Value>
                    </Eq>
                    <Eq>
                        <FieldRef Name="Field2" />
                        <Value Type="Text">Value 2</Value>
                    </Eq>
                </And>
                <Eq>
                    <FieldRef Name="Field2" />
                    <Value Type="Text">Value 3</Value>
                </Eq>
            </Or>
        </Where>
    </Query>
</View>
```

## SQL Query #004

1. "`SELECT * FROM List WHERE Field1 = ? AND Field2 = ? OR Field2 = ?`", `['Value 1', 'Value 2', 'Value 3']`
2. "`SELECT * FROM List WHERE Field1 = ? AND (Field2 = ? OR Field2 = ?)`", `['Value 1', 'Value 2', 'Value 3']`

```
<View>
    <Query>
        <Where>
            <And>
                <Eq>
                    <FieldRef Name="Field1" />
                    <Value Type="Text">Value 1</Value>
                </Eq>
                <Or>
                    <Eq>
                        <FieldRef Name="Field2" />
                        <Value Type="Text">Value 2</Value>
                    </Eq>
                    <Eq>
                        <FieldRef Name="Field2" />
                        <Value Type="Text">Value 3</Value>
                    </Eq>
                </Or>
            </And>
        </Where>
    </Query>
</View>
```
