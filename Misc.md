## Misc Code/Discussions 


> > it requires the consumer of the custom element to know whether the element has implemented something as a property or as an attribute
> 
> That's not something React should worry as Rob said in my opinion, it's the custom element author's responsability to inform the user how the element works.
> 
> And it's actually the way that we need to do it today, for example think about the `<video>` element, let's say you need to mute it or change the current time inside a component.
> 
> `muted` works as a boolean attribute
> 
> ```js
> render() {
>   return (
>     <div className="video--wrapper">
>       <video muted={ this.state.muted } />
>     </div>
>   );
> }
> ```
> 
> For the current time you need to create a `ref` pointing to the video element and change the property.
> 
> ```js
> render() {
>   return (
>     <div className="video--wrapper">
>       <video ref={ el => this.video = el } muted={ this.state.muted } />
>     </div>
>   );
> }
> ```
> 
> Then create an event handler, an instance method and manually set the property to the DOM element.
> 
> ```js
> onCurrenTimeChange(e) {
>   this.video.currentTime = e.value;
> }
> ```
> 
> If you think about it it kinda breaks the declarative model React itself imposes with its API and JSX abstract layer since the `currentTime` it's clearly a state in the wrapper component, with property binding we would still need the event handler but the JSX abstraction model would be more declarative and refs wouldn't be necessary just for this:
> 
> ```js
> render() {
>   return (
>     <div className="video--wrapper">
>       <video muted={ this.state.muted } @currentTime={ this.state.currentTime } />
>     </div>
>   );
> }
> ```
> 
> My point is that whether you are relying on native or custom elements, you still need to know your way around them based on documentation, the difference that in the second case it should come from the custom element's author.
> 

