# Making an issue

## Header

Fields
* **Blocked by** If the issue is blocked by another issue link here along with explanation of necessary.
* **Deadline** If the issue has a separate deadline from the sprint (Bad idea?) or for use in planning project board.
* **Priority** Can be Low, N/A, Medium, High and Dear God.
* **Component** Used to categorize a issue into a component Eg: Colour. Allows us to search then for all issues relating to a component. 

### Examples

#### Spike Report Issue
I need a spike report about the colour.

Labels:
*  Documentation

---

**Blocked By**: #4 (Spike Report Colour Red), #5 (Spike Report Colour Green)

**DeadLine**: N/A

**Priority**: High

**Component**: Colour

---

Mark Down
```

**Blocked By**: #4 (Spike Report Colour Red), #5 (Spike Report Colour Green)

**DeadLine**: N/A

**Priority**: High

**Component**: N/A

```


#### Bug in software
Crashes the login page when x is pressed 20 times and you spin around 3 / 4 times.

Labels:
*  Bug

---

**Blocked By**: None

**DeadLine**: N/A

**Priority**: Low

**Component**: Customer_Login

After commit a5c3785ed8d6a35868bc169f07e40e889087fd2e when x is pressed 20 times and you spin around 3 / 4 times the page crashes and dumps this.

etc, etc. 

---

Mark Down
```

**Blocked By**: None

**DeadLine**: N/A

**Priority**: Low

**Component**: Customer_Login

After commit a5c3785ed8d6a35868bc169f07e40e889087fd2e when x is pressed 20 times and you spin around 3 / 4 times the page crashes and dumps this.

etc, etc. 

```

# Closing An issue

## Documentation Label
 You should leave a comment linking to the documentation location.

Example:

Issue: Make header for issues including required data.

Closing comment: Can be found [here](https://github.com/sardap/Capstone-2019-Data-Sharing/wiki/Using-Issues/)