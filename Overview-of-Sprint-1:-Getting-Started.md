## Sprint 1 Accomplishments and Updates:

Link to Sprint #1: [https://github.com/zanemooney/robofriends_cis486/milestone/1?closed=1](https://github.com/zanemooney/robofriends_cis486/milestone/1?closed=1)

**Issue #1: Remove Emails from Robo Friends | Front End** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/1)

Code for after email removal in Card.js
```
<div>
    <h2>{name}</h2>
</div>
```

***


**Issue #2 : Removing Emails from Database | Back End** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/2)

- [x] Go to the GUI of serverless database management system and delete the email row. 
- [x] Remove the emails from the back end.

***

**Issue #3 : Change Format to Vertical Scrolling Robot Pictures** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/3)

Reformatted the robots in Scroll.js
```
<div style={{overflow: "scroll", border: "5px solid black", height: "800px", width: "400px"}}>
    {props.children}
</div>
```

Adding the profiles on each side of robots in App.js:
```
<section className="flex justify-around mr2">
    <GirlDevs />
    <Scroll>
        <CardList robots={filteredRobots}/>
    </Scroll>
    <BoyDevs />
</section>
```

***

**Issue #4 : Decrement Votes | Back End** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/4)

![Picture of code from Issue #4](https://user-images.githubusercontent.com/89221221/157768078-6bb45702-25e3-44c4-a3cd-10813e02d8b8.png)

***

**Issue #5: Create Button JS** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/5)

_What Melody Did_
```
<div id={`${id}`} className='tc bg-light-green dib br3 pa3 ma2 grow bw2 shadow-5'>
    <img alt="robots" src={` https://robohash.org/set_set1/bgset_any/${id}?size=200x200`} />
    <div>
        <h2>{name}</h2>
         <Button />
    </div>
</div>
```

***

**Issue #6: Adding Up/Down Voting Assets | Front End** [[LINK]](https://github.com/zanemooney/robofriends_cis486/pull/6)

[Click here for Pull Request](https://github.com/zanemooney/robofriends_cis486/commit/293632cfb1a6917ceddb53b9d3446dfdabc86c27)

Added the following pictures to be our upvote and downvote icons.

![image](https://user-images.githubusercontent.com/89221221/160007633-82928e3f-ce35-4775-99f0-c4f4ef3aaad7.png)
![image](https://user-images.githubusercontent.com/89221221/160007644-b86a5ee1-6ff3-42ce-b22a-c5a578f61ed5.png)


***

**Issue #7: Alter the DOM ID's** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/7)

[Link to Pull Request](https://github.com/zanemooney/robofriends_cis486/commit/7047817e52a8a5c04e7ea1e04fc5471fa77ca7c8)

Mark did a lot of back-end coding here.. the only way to fully understand it is by looking at the pull request.

***

**Issue #8: Transfer code from Button.js to Card.js** [[LINK]](https://github.com/zanemooney/robofriends_cis486/issues/8)

![image](https://user-images.githubusercontent.com/89221221/160007965-4dbc6f6e-a22c-4ddb-8e8b-8769310b3436.png)


***

**Issue #9: Moved button from Button.js to Card.js** [[LINK]](https://github.com/zanemooney/robofriends_cis486/pull/9)


[https://github.com/zanemooney/robofriends_cis486/pull/9](https://github.com/zanemooney/robofriends_cis486/pull/9)

## Product status:

Our product functionally speaking is 100% complete w/ the requirements set by Sprint 1. We have completed the round-trip of data between front-end and back-end and now are looking forward to starting [Sprint 2: Developing the Final Product](https://github.com/zanemooney/robofriends_cis486/milestone/2).

## Team Roles:

**Zane Mooney:**

Project management. Keeping repository/issue cards clean and concise to be readable to any user who journeys into our repo.


**Melody Nolte:**

Primary front-end developer. Assisted Katrina in any issue cards w/ label "front-end."


**Katrina Yates:**

Primary front-end developer. Assisted Melody in any issue cards w/ label "front-end."


**Mark Johnson:**

Primary back-end developer. Completed any issue cards w/ label "back-end."

With a group of four, our roles were selected relatively easily and have been very productive ever since the beginning. Any mistakes or hiccups along the way have been dealt with swiftly with the help of Dr. Cumbie or DuckDuckGo. 