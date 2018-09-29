<!-- Update the TOC by running "doctoc --github --title '## Contents' --maxlevel 3 JavaScript-API.md"  -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contents

- [JavaScript](#javascript)
- [Modules](#modules)
  - [Requests](#requests)
  - [PhotoLibrary](#photolibrary)
  - [Sound](#sound)
- [Events](#events)
  - [Global Events](#global-events)
  - [Object Events](#object-events)
- [Values](#values)
  - [Point](#point)
  - [Size](#size)
  - [Rectangle](#rectangle)
  - [Vector](#vector)
  - [UUID](#uuid)
  - [Color](#color)
  - [Texture](#texture)
- [Creation](#creation)
  - [ResourceManager](#resourcemanager)
  - [KeyValueStore](#keyvaluestore)
- [Objects](#objects)
  - [BaseObject](#baseobject)
  - [Control](#control)
  - [Alert](#alert)
  - [Button](#button)
  - [CameraCaptureView](#cameracaptureview)
  - [FingerPaintView](#fingerpaintview)
  - [ForceObject](#forceobject)
  - [Beacon](#beacon)
  - [Label](#label)
  - [MultiView](#multiview)
  - [MultiViewCell](#multiviewcell)
  - [ColorView](#colorview)
  - [GradientView](#gradientview)
  - [ParticleSystem](#particlesystem)
  - [SalesforceView](#salesforceview)
  - [ScrollView](#scrollview)
  - [ScrollContentView](#scrollcontentview)
  - [Shape](#shape)
  - [Slider](#slider)
  - [ImageView](#imageview)
  - [Switch](#switch)
  - [TableView](#tableview)
  - [TextField](#textfield)
  - [TextInput](#textinput)
  - [TextView](#textview)
  - [VideoView](#videoview)
  - [WebView](#webview)
  - [ThreeDView](#threedview)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## JavaScript

PencilCase makes the JavaScript standard library available, such as functions available on the Math and Date objects. PencilCase also allows you to use the following libraries, which are loaded by default:

- [rsvp.js](https://github.com/tildeio/rsvp.js) v3.0.13
- [Lo-Dash](https://lodash.com/) v2.4.1
- [Regenerator](https://facebook.github.io/regenerator/)
- [co](https://github.com/tj/co)

## Modules

### Requests

Web requests are possible with the `Requests` module.

#### Methods

##### get

###### Arguments

- url: String

###### Returns

- result: Promise

###### Example

```js
var json = yield Request.get('http://api.openweathermap.org/data/2.5/weather?q=Calgary,CA').then(JSON.parse).catch(function(error) {
    console.log('Error: ' + error);
});
console.log(json.main.temp);
```

##### post

###### Arguments

- url: String
- params: Object

###### Returns

- result: Promise

###### Example

```js
var result = yield http://Request.post { person: { name: 'kelly' }}).then(JSON.parse).catch(function(error) {
    console.log('Error: ' + error);
});
console.log(json.validate);
```

### PhotoLibrary

The user's photo library is accessible with the `PhotoLibrary` module. 

#### Methods
##### loadLastImageFromImageLibrary

Returns a Promise that resolves with the last image taken as a Texture, or `null` if there was an error. 

###### Returns

- promise: Promise

###### Example

```js
var lastPhotoTexture = yield PhotoLibrary.loadLastImageFromImageLibrary();
```

### Sound

#### Methods
##### playSoundAtPath

The returned Promise resolves when the sound finishes playing, or immediately if the path or sound is invalid

###### Arguments

- path: String

###### Returns

- promise: Promise

##### playSoundWithUUID

The returned Promise resolves when the sound finishes playing, or immediately if the UUID is invalid

###### Arguments

- uuid: String

###### Returns

- promise: Promise

## Events

We use EventEmitter for a global `Event` object as well as by extending the Object prototype so that all native and bridged objects can observe and fire events themselves. It's acknowledged that it's generally bad to extend Object.prototype, but we're evaluating scripts in a controlled context so it's not an issue.

### Global Events

Global events are fired on the global Event object.

`Event.on('timelineFinished', function(timelineName) { //... });`

Event Name | Arguments | Notes
-----------|-----------|------
cardLoad | |
cardUpdate | |
timelineFinished | timelineName (String) | 
keyPress | keyCode (String), modifierFlags (String), count (Number) | 
iBeaconEnteredRegion | uuid (String) | 
iBeaconExitedRegion | uuid (String) | 
iBeaconChangedProximity | uuid (String), majorID (String), minorID (String), proximity (String) | 
myoPoseChanged | pose: (String: rest, fist, waveIn, waveOut, fingersSpread) |

### Object Events

Certain events will be triggered on objects by the runtime. You can listen for these events with a consistent API:

`node.on('collision', function(nodeA, nodeB) {  //... });`

Each object will list its supported events below.

## Values

### Point
#### Properties

- x: Number
- y: Number

### Size
#### Properties

- width: Number
- height: Number

### Rectangle
#### Properties

- x: Number
- y: Number
- width: Number
- height: Number

### Vector
#### Properties

- dx: Number
- dy: Number

### UUID

UUID stands for universal unique identifier, and is created with the UUID module.

#### Methods

##### uuid

###### Returns

- uuid: String

### Color

#### Methods

##### colorWithWhite
###### Arguments

- white: Number
- alpha: Number

###### Returns

- color: Color

##### colorWithHSBAComponents
###### Arguments

- hue: Number
- saturation: Number
- brightness: Number
- alpha: Number

###### Returns

- color: Color

##### colorWithRGBAComponents
###### Arguments

- red: Number
- green: Number
- blue: Number
- alpha: Number

###### Returns

- color: Color

##### blackColor
###### Returns

- color: Grayscale color with 0% white

##### darkGrayColor
###### Returns

- color: Grayscale color with 33% white

##### lightGrayColor
###### Returns

- color: Grayscale color with 66% white

##### whiteColor
###### Returns

- color: Grayscale color with 100% white

##### grayColor
###### Returns

- color: Grayscale color with 50% white

##### redColor
###### Returns

- color: RGB color with 100% red, 0% green, 0% blue

##### greenColor
###### Returns

- color: RGB color with 0% red, 100% green, 0% blue

##### blueColor
###### Returns

- color: RGB color with 0% red, 0% green, 100% blue

##### cyanColor
###### Returns

- color: RGB color with 0% red, 100% green, 100% blue

##### yellowColor
###### Returns

- color: RGB color with 100% red, 100% green, 0% blue

##### magentaColor
###### Returns

- color: RGB color with 100% red, 0% green, 100% blue

##### orangeColor
###### Returns

- color: RGB color with 100% red, 50% green, 0% blue

##### purpleColor
###### Returns

- color: RGB color with 50% red, 0% green, 50% blue

##### brownColor
###### Returns

- color: RGB color with 60% red, 40% green, 20% blue

##### clearColor
###### Returns

- color: Grayscale color with 0% white, 0% alpha

### Texture

#### Class methods
##### textureWithUUID
###### Arguments

- uuid: String

###### Returns

- texture: Texture

##### textureWithRelativeImagePath
###### Arguments

- relativePath: String

###### Returns

- texture: Texture

## Creation

#### Methods
##### createImageView
###### Arguments

- texture: Texture

###### Returns

- imageView: ImageView

### ResourceManager
#### Properties
##### resources: Object

Maps resource UUIDs (String) to their relative path (String).

### KeyValueStore

Each creation has its own key-value store. This allows you to store an object with an identifying string for later retrieval. An example use case for this would be to store a player's score throughout a game, even across different cards in a creation.

`KeyValueStore` is a reference to the store for the current running creation.

The store also supports collections, which is a key namespace. This allows you to store a score for each card by using a different collection name for each card.

Any native JS types should go be converted to the appropriate Objective-C type (per JSValue.h). Any JS wrapper objects around bridged Objective-C types will require the Objective-C object to implement the NSCoding protocol in order to be able to be serialized into the store. This means that, for example, blocks or any non-NSCoding compliant class will fail to be stored. The following exported Objective-C types fully implement NSCoding:

- Color
- Texture
- UUID
- BaseObject

Other object types will likely store successfully, but because they don't override the NSCoding methods it won't have all of the correct state serialized.

#### Methods

##### setValue

###### Arguments

- value
- key: String
- collection: String (Optional)
- successCallback: Function (Optional) The stored value is passed as an argument
- failureCallback: Function (Optional) The error string is passed as an argument

###### Example

```js
KeyValueStore.setValue(score + 1, 'score', 'level1', success, failure);
```

##### getValue

###### Arguments

- key: String
- collection: String (Optional)

###### Returns

- value

###### Example

```js
var score = KeyValueStore.getValue('score', 'level1');
```

##### allKeysInCollection

###### Arguments

- collection: String

###### Returns

- keys: Array[String]

###### Example

```js
var keys = KeyValueStore.allKeysInCollection('Users');
_.each(keys, function(key) {
  var user = KeyValueStore.getValue(key, 'Users');
  log('Fetched user named: ' + user.name);
});
```

## Objects

### BaseObject

Inherits from Object

#### Constructor
##### Arguments

None

#### Properties

##### frame: Rectangle
##### position: Point
##### zPosition: Number
##### zRotation: Number
##### xScale: Number
##### yScale: Number
##### size: Size
##### contentSize: Size
##### speed: Number
##### alpha: Number
##### paused: Boolean
##### hidden: Boolean
##### userInteractionEnabled
##### parent: BaseObject
##### children: Array[BaseObject]
##### name: String

##### addedAt: Date

The date and time that the object was added to its parent.

#### Instance methods

##### calculateAccumulatedFrame
##### addChild
###### Arguments

- child: BaseObject

##### insertChildAtIndex
###### Arguments

- child: BaseObject
- index: Number

##### removeChildrenInArray
###### Arguments

- children: Array[BaseObject]

##### removeAllChildren
##### removeFromParent
##### childNodeWithName:(NSString *)name
###### Arguments

- name: String

###### Returns

- node: BaseObject

##### inParentHierarchy
###### Arguments

- parent: BaseObject

###### Returns

- in: Boolean

##### containsPoint
###### Arguments

- point: Point

###### Returns

- contains: Boolean

##### nodeAtPoint
###### Arguments

- point: Point

##### Returns

- node: BaseObject

##### nodesAtPoint
###### Arguments

- point: Point

###### Returns

- nodes: Array[BaseObject]

##### convertPointFromNode
###### Arguments

- point: Point
- node: BaseObject

###### Returns

- point: Point

##### convertPointToNode
###### Arguments 

- point: Point
- node: BaseObject

###### Returns

- point: Point

##### intersectsNode
###### Arguments

- node: BaseObject

###### Returns

- intersects: Boolean

##### applyTemplateNamed
###### Arguments

- name: String

#### Events

Event Name | Arguments | Notes
-----------|-----------|------
collision | nodeA (SKNode), nodeB (SKNode) |
tap | location (Object), numberOfTaps (Number), numberOfTouches (Number), tappedNode (SKNode) |
swipe | location (Object), direction (String: left, right, up, down), numberOfTouches (Number), swipedNode (SKNode) |
longPress | location (Object), numberOfTaps (Number), numberOfTouches (Number), pressedNode (SKNode) | Continuous
pan | location (Object), translation (Object), velocity (Object), pannedNode (SKNode) | Continuous
pinch | location (Object), direction (String: open, close), pinchedNode (SKNode) | Continuous
touch | location (Object), numberOfTouches (Number), touchedNode (BaseObject) | Continuous

Continuous gesture events will have one of the suffixes "Began", "Changed" or "Ended" added to the event name when triggered. For example: "longPressBegan" is triggered when the long press begins.

### Control

Inherits from ImageView

#### Properties
##### state: Number
##### enabled: Boolean
##### selected: Boolean
##### highlighted: Boolean
##### continuous: Boolean
##### tracking: Boolean
##### touchInside: Boolean

### Alert

Inherits from Object

#### Methods
##### showAlert
###### Arguments

- title: String
- message: String
- callback: Function

### Button

Inherits from Control

#### Properties
##### title: String
##### togglesSelectedState: Boolean
##### zoomWhenHighlighted: Boolean
##### horizontalPadding: Number
##### verticalPadding: Number
##### background: ImageView, read-only
##### label: Label, read-only
#### Instance methods
##### setBackgroundTextureForState
###### Arguments

- texture: Texture
- state: Number

#### Events

Event Name | Arguments | Notes
-----------|-----------|------
toggled | state (String: "on", "off") |

### CameraCaptureView

Inherits from ImageView

#### Properties
##### imageSprite: ImageView
##### spriteFrame: Texture
#### Events

Event Name | Arguments | Notes
-----------|-----------|------
photoCaptured | texture (Texture) |

### FingerPaintView

Inherits from ImageView

#### Properties
##### pressToShowColorPalette: Boolean
##### lineColor: Color
##### lineWidth: Number
#### Instance Methods
##### clear

### ForceObject

Inherits from ImageView

#### Properties
##### enabled: Boolean
##### drawArrow: Boolean

### Beacon

Inherits from Object

#### Constructor
###### Arguments

- configuration: Object
    - beaconName: String
    - beaconUUID: String
    - beaconMajorId: String
    - beaconMinorId: String

#### Properties
##### beaconUUID: String
##### beaconMajorId: String
##### beaconMinorId: String

### Label

Inherits from Object

#### Properties
##### horizontalAlignment: Number
##### verticalAlignment: Number
##### string: String
##### anchorPoint: Point , readonly
##### fontName: String
##### fontSize: Number
##### fontColor: Color

### MultiView

Inherits from ImageView

#### Properties
##### focusedCellIndex: Number
##### nextIndex: Number, readonly
##### previousIndex: Number, readonly
##### showPageIndicator: Boolean
#### Instance Methods
##### nextView
###### Arguments

- transitionType: Number
- transitionDuration: Number

##### previousView
###### Arguments

- transitionType: Number
- transitionDuration: Number

##### goToView
###### Arguments

- viewIndex: Number
- transitionType: Number
- transitionDuration: Number

#### Events

Event Name | Arguments | Notes
-----------|-----------|------
focusedViewChanged | newViewIndex (Number) |

### MultiViewCell

Inherits from ImageView

### ColorView
#### Properties
##### colorBlendFactor: Number
##### color: Color
##### blendMode: Number
##### anchorPoint: Point
##### size: Size

### GradientView

Inherits from ImageView

#### Properties
##### startColor: Color
##### endColor: Color

### ParticleSystem

Inherits from ImageView

#### Properties
##### birthRate: Number
##### savedBirthRate: Number
##### particleRotationDegrees: Number
##### particleRotationDegrees: Number
##### emissionAngleDegrees: Number
##### emissionAngleDegreesRange: Number
##### startColor: Color
##### endColor: Color
##### resetOnVisibilityToggle: Boolean
##### gravity: Point
##### particleTexture: Texture
##### particleZPosition: Number
##### particleZPositionRange: Number
##### particleZPositionSpeed: Number
##### particleBlendMode: Number
##### particleColor: Color
##### particleColorRedRange: Number
##### particleColorGreenRange: Number
##### particleColorBlueRange: Number
##### particleColorAlphaRange: Number
##### particleColorRedSpeed: Number
##### particleColorGreenSpeed: Number
##### particleColorBlueSpeed: Number
##### particleColorAlphaSpeed: Number
##### particleColorBlendFactor: Number
##### particleColorBlendFactorRange: Number
##### particleColorBlendFactorSpeed: Number
##### particlePosition: Point
##### particlePositionRange: Vector
##### particleSpeed: Number
##### particleSpeedRange: Number
##### emissionAngle: Number
##### emissionAngleRange: Number
##### xAcceleration: Number
##### yAcceleration: Number
##### particleBirthRate: Number
##### numParticlesToEmit: Number
##### particleLifetime: Number
##### particleLifetimeRange: Number
##### particleRotation: Number
##### particleRotationRange: Number
##### particleRotationSpeed: Number
##### particleSize: Size
##### particleScale: Number
##### particleScaleRange: Number
##### particleScaleSpeed: Number
##### particleAlpha: Number
##### particleAlphaRange: Number
##### particleAlphaSpeed: Number
##### particleAction: Action
##### targetNode: BaseObject

#### Methods
##### fromTemplateNamed
###### Arguments

- name: String

###### Returns

- particle: Particle

### SalesforceView

Inherits from ImageView

#### Instance methods
##### postLeadToSalesforce

### ScrollView

Inherits from ImageView

#### Properties
##### pagingEnabled: Boolean
##### userScrollEnabled: Boolean

### ScrollContentView

Inherits from ImageView

### Shape

Inherits from ImageView

### Slider

Inherits from ImageView

#### Properties
##### minimumValue: Number
##### maximumValue: Number
##### currentValue: Number
#### Events

Event Name | Arguments | Notes
-----------|-----------|------
valueChanged | slider (Slider) |

### ImageView

Inherits from BaseObject

#### Properties
##### spriteFrame: Texture
##### colorRGBA: Color

#### Class methods
##### imageWithName
###### Arguments

- name: String

###### Returns

- image: ImageView

### Switch

Inherits from ImageView

#### Properties
##### isOn: Boolean
#### Events

Event Name | Arguments | Notes
-----------|-----------|------
toggled | state (String, "on", "off") |

### TableView

Inherits from ImageView

#### Properties
##### backgroundColor: Color
##### enableRefreshControl: Boolean

#### Instance methods
##### endRefreshing

#### Events

Event Name | Arguments | Notes
-----------|-----------|------
cellSelected | cell UUID (String) | 
cellInfoButtonPressed | cell UUID (String) |

### TextField

Inherits from Control

#### Properties
##### isSecureText: Boolean
#### Events

Event Name | Arguments | Notes
-----------|-----------|------
editingBegan | |
editingFinished | |

### TextInput

Inherits from ImageView

#### Properties
##### text: String
##### fontName: String
##### fontSize: Number
##### backgroundSpriteFrame: Texture
#### Events

Event Name | Arguments | Notes
-----------|-----------|------
editingBegan | |
editingFinished | |

### TextView

Inherits from ImageView

#### Properties
##### string: String

### VideoView

Inherits from ImageView

#### Properties
##### timelineRepeat: Number
##### posterFrameTime: Number

### WebView

Inherits from ImageView

#### Properties
##### currentURL: String
##### homeURL: String

#### Instance methods
##### back
###### Arguments

- callback: Function

##### forward
###### Arguments

- callback: Function

##### refresh
###### Arguments

- callback: Function

##### stop
###### Arguments

- callback: Function

##### home
###### Arguments

- callback: Function

#### Events

Event Name | Arguments | Notes
-----------|-----------|------
stateChanged | state (String: "started", "finished", "failed") |

### ThreeDView

Inherits from ImageView
