We'll go though on how to setup your own project. We'll assume that you know Java and you're using Eclipse IDE (I mean, Eclipse IDE is good tho, it uses less resource and easy to use).

# Cloning Repo
Why the hell do we need to do this? That's because TheBusyBiscuit already created for us the addon template. Simply go to [this](https://github.com/TheBusyBiscuit/Slimefun4-Addon) page and clone it. You can also click the ``Use this template`` if you want to use with GitHub.

The most easiest way to clone it is to download it. Simply download it as ZIP file, then decompress it and put it to your workspace folder.

Another way to clone it is by open a terminal in your workspace folder, then type ``git clone https://github.com/TheBusyBiscuit/Slimefun4-Addon``

# Import dat Maven project
Once you've cloned, you have to import it. Head over to your IDE, then right click on ``Package Explorer`` > ``Import`` > ``Maven`` > ``Existing Maven Projects``. You can also click ``File`` > ``Import`` to open ``Import`` dialog.

Click ``Next``. Now, you'll need to select the root directory. Click ``Browse...`` and select the directory that you've downloaded/cloned. Make sure that the directory must have ``pom.xml``, otherwise it won't detect the project.

After that, select ``pom.xml``, then click ``Finish``

# Editing ``pom.xml``
Open ``pom.xml`` in ``Package Explorer``, then click ``Overview``. You can find that button at the bottom of the text editor.

Now look closer to ``Artifact`` section. As you can see, there's Group ID and Artifact ID. Those can be whatever you want. I recommend to change Group ID to ``me.<your username>`` and Artifact ID to ``<your addon name>``.

# Now what?
Once you've imported the project, it's now ready to do epic stuffs...