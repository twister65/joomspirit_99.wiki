Welcome to the joomspirit_99 wiki!

### Add hover 3D effect to an image

Enable hover3d in the general configuration panel.

Populate the _img_ tag like this : 

    <div class="hover3d">
      <div class="hover3d-card">
        <div class="hover3d-image"><img src="images/example.jpg" alt="" /></div>
      </div>
    </div>

You can mix other image effects with the hover 3D.
As example : 

    <figure class="effect-image-1">
      <div class="hover3d">
        <div class="hover3d-card">
          <div class="hover3d-image"><img src="images/image.png" alt="" /></div>
          <figcaption>
            <h3>Example of <span>Title</span></h3>
            <p>Description example</p>
            <a href="#">View more</a>
          </figcaption>
        </div>
      </div>
    </figure>


See online documentation, for other image effects : 
http://www.template-joomspirit.com/template-joomla/template-99/index.php?option=com_content&view=article&id=72&Itemid=238


### Add hover plate effect to a module position
Customize plate effect in the animations configuration panel.
See online documentation, for options : 
https://github.com/krebszattila/jquery-plate#options

To disable the plate effect for a module position, simply set the options to zero. As example : 
perspective: 0, maxRotation: 0, animationDuration: 0