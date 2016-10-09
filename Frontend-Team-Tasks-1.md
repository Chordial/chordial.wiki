# Frontend Team Tasks 1
The new cards added to the Trello this week with a purple label on them (the frontend label) will represent the tasks you have to finish by Sunday. Every member on the frontend team has been added to each one, and there is a checklist on it to mark off when you've finished it. If you're the first person to start working on it, move it to the Doing category. When the last person has finished it, it can be moved to the Done category.

Each card should have some resources in the description to help with the resource process, and potentially some other relevant material. You are free to use this stuff and I can reccomend it personally, but if you already know the relevant material or find a better resource, you can do your own thing. 

## Task 1: Learn C# Basics
To use Xamarin, you will need to know C#. You do not have to be an expert, but you should be familiar with the syntax enough that you can figure out what is going on if you spend some time reading code. There are several resources that I linked, but honestly, there are probably thousands of great tutorials, books, interactive sites, and videos online if you google for them.

## Task 2: Do a Xamarin tutorial
I've linked a great Xamarin quick start tutorial in the resources, and some notes to go along with it [here](https://github.com/Chordial/chordial/wiki/Making-your-first-Xamarin-App). Setting up the Xamarin environment can be more difficult than anticipated, so i've provided some instructions for Mac. If you use Windows, you will need to use Xamarin for Visual Studio  The explanations about the tutorial also apply to Windows, just not the setup stuff. I do not use Windows, but if you are having trouble getting things working, let me know.

## Task 3: Commit to the Frontend repository
To do this, you will need to clone the Chordial frontend repo with `git clone https://github.com/Chordial/chordial-frontend`. Then you will need to check out the feature branch we are using for this task by doing `git checkout everyone-commits`.

Now, you need to add a couple things to the source code and layout to demonstrate that you have your Xamarin environment set up and you're prepared to start working as a team. Take a look in **ChordialPage.xaml**. This is the layout of the app's screen. Within it, there are several labels inside a vertical stack layout. One of the labels is a label I placed to show my name on the app's screen:  
`<Label Text="Rick 👽" VerticalOptions="CenterAndExpand" HorizontalOptions="Center" />`  
Add one for your name!

Below the label is a button I also made for myself:  
`<Button x:Name="rickButton" Text="Rick's Button" Clicked="OnClickRick" />`  
Make a similar button for yourself.

As you hopefully know by this point, adding the button in the layout is not enough to make it do anything. you need to make a corresponding function for it. Open up **ChordialPage.xaml.cs**. The corresponding function that I referred to in my button earlier as `Clicked="OnClickRick"` is defined here as  

	async void OnClickRick(object sender, EventArgs e)
	{
		await this.DisplayAlert("Kawaii", "Are hamsters the best?", "Yes", "Yes \ud83d\udc39");  
	} 

Add a function corresponding to your own button, like I did with mine. You can just do the same alert-type of thing I did, or something else if you're more familiar with Xamarin. The goal is just to make sure everyone can start working on the project - Git ready, Xamarin Studio ready, and C# learned.

After you have changed the files to add your stuff, `git add <file>` them and then commit them like `git commit -m "Add Rick's button and label`, making sure to write a terse but descriptive, present-tense commit message. Then `git push origin everyone-commits` to push your new changes to the GitHub's version of the everyone-commits branch. Once everyone has finished this, we can do a real pull-request branch merge on Sunday!