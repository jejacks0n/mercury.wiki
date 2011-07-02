This page explains the different ways that you can customize Mercury for your specific needs.  One of the easiest ways is to add your own toolbar buttons, which you can do directly from the configuration.

## Adding Actions (Buttons and Behaviors) ##
Let's say you want to provide some basic markup, like a title, paragraph tag, and a styled link.  You can add a new button to the configuration:

    titleAndContent: ['Simple Markup', 'Inserts a title, paragraph tag, and a button']

Now, define a behavior for it in the behaviors section of the configuration:

    titleAndContent: function(selection) {
      var url = prompt('Enter the link for the button');
      selection.replace('<h2>Title</h2><p>content</p><a href="' + url + '" class="button">button</a><hr/>');
    }

That's it.  Now you have a button that will insert a predefined set of markup, along with a user provided url.

To change existing functionality you can follow a very similar pattern.  Let's say you want to insert an image instead of an HR tag when a user clicks the Insert HR button.  Because behaviors are used before the default actions defined in Mercury.Regions.Editable.actions you can override existing behavior, which you can check for all the default actions.

Define a behavior in the configuration:
  
    horizontalRule: function(selection) {
      selection.replace('<img src="/rule.gif" class="horizontal-rule">');
    }

Now when a user inserts a horizontal rule, they'll actually get the image tag.

If you're more interested in how these aspects work, and want to know some of the more complex things that you can do with them please check the source.  Almost all aspects of Mercury regions were written using this command pattern.