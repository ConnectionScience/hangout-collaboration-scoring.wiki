Key Links:

# Submits a request to update the value of the shared state object.
https://developers.google.com/+/hangouts/api/gapi.hangout.data#gapi.hangout.data.submitDelta

submitDelta(
  opt_updates,
  opt_removes
)

Submits a request to update the value of the shared state object.
See also: gapi.hangout.data.onStateChanged

opt_updates : Object.<string, string>  

Key/value pairs to add or overwrite. The value in each key/value pair must be a string. Notably, the value must not be any of a number, boolean, object, array, function, null, or undefined.

opt_removes : Array.<string>

A (possibly empty) array of key names to remove.

# Updates state object when new person talking
https://developers.google.com/+/hangouts/api/gapi.hangout.data#gapi.hangout.data.onStateChanged

onStateChanged.add(
  callback
)


Adds a callback to be called when a new version of the shared state object is received from the server. The parameter to the callback is a StateChangedEvent.
Note that the callback will be called for changes in the shared state which result from submitDelta calls made from this participant's app.
See also: gapi.hangout.data.clearValue, gapi.hangout.data.setValue, gapi.hangout.data.submitDelta
callback : function(StateChangedEvent)
The callback to add.
