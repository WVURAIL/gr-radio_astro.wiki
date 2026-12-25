# Updating DSPIRA Files

1. Open the terminal window.
2. From your home directory (`cd `), go to the gr-radio_astro folder: `cd gr-radio_astro`
3. Type `git status`. Check the "On branch ..." statement at the top. You want to be in the *main* branch. To get there, type `git checkout main`. With GNU Radio 3.8 (Ubuntu 20.04), use the branch *gr38* instead: type `sudo apt install swig` and `git checkout gr38`, and read *gr38* for *main* in the next steps.
3. If a warning message shows up about local changes made that could overwrite files, type `git stash`.
5. Type `git status` to check that you are "On branch main".
6. Type `git pull`.
   * If a warning message shows up about local changes made that could overwrite files, type `git stash`.
   * Then type `git pull` again.
8. Change to the `build` directory: `cd build`
9. Type `rm -rf *`. NOTE: Make sure you are in the `build` directory before typing `rm -rf *`! Lines that end in "Permission denied" are harmless.
10. Then run the following: 
```
cmake ..
sudo make && sudo rm -f /usr/local/lib/*/libgnuradio-radio_astro.so*
sudo make install
sudo ldconfig
```
10. The update is complete.

# To Run the updated `spectrometer_w_cal.grc` file:
1. Open Gnuradio from the terminal window by typing `gnuradio-companion`
2. Close any previous version of `spectrometer_w_cal.grc` that might be open in Gnuradio.
3. Open the new version of `spectrometer_w_cal.grc` from the folder `/gr-radio_astro/examples/DSPIRA/`
4. Open the program.
5. Before running, open the **prefix** variable box in the upper right corner of the Gnuradio canvas,
   and change the folder path name in the **Value** box.
   HINT: A method for reducing path name errors is described as follows:

       a. Open the File Navigation window (folder icon).
       b. Navigate to the folder to which you want to save the spectrum files.
       c. Right click on the folder.
       d. Select Properties. 
       e. Double click the "Parent folder:" path and copy it to the clipboard.
       d. In the prefix variable box in the `spectrometer_w_cal.grc` program, paste the path name inside the 
          quotes in the **Value** box. (Delete any existing path name.)
       e. Then append the actual folder name to the end of the parent path. Be sure to separate folder
          names with a / and end with a /.
       d. Example: 
              Parent folder: home/Jansky/radio_astronomy
              data folder name: horn_data_2020
              Value to type into the "prefix" variable box: "home/Jansky/radio_astronomy/horn_data_2020/"
 

 




   
6. The program should be ready to run on your computer!