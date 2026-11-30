# assiment - Process Management, Linker and Loader
##discription
- how to create a process using `fork()`
- how to start, stop, pause and resume a process from the terminal
- what the linker does : linked two .C files together
- what the loader does : used `ldd` to see the libraries a program needs
  
My answers and explanations are in `answers.txt`.


## screenshoots:
1-<img width="1017" height="336" alt="Screenshot 2026-11-30 212720" src="https://github.com/user-attachments/assets/3c12b507-4473-4617-8238-2a5ea05c393d" />
2-<img width="883" height="179" alt="Screenshot 2026-11-30 213353" src="https://github.com/user-attachments/assets/6d292983-05aa-4425-87bb-da56aafd2169" />
3-<img width="760" height="195" alt="Screenshot 2026-11-30 213418" src="https://github.com/user-attachments/assets/b112fc3f-e8ce-420e-aee3-2865930c9d7a" />
4-<img width="1126" height="216" alt="Screenshot 2026-11-30 213433" src="https://github.com/user-attachments/assets/a119b84a-19fd-48e7-bd2a-4194c1015c42" />
5-<img width="1552" height="320" alt="Screenshot 2026-11-30 213554" src="https://github.com/user-attachments/assets/61ae4bce-b7bf-4006-9ddb-880a23c688ac" />
6-<img width="1522" height="580" alt="Screenshot 2026-11-30 214350" src="https://github.com/user-attachments/assets/4176fcf1-97d3-4e4a-9d06-8a71eb5cdf34" />
7-<img width="1531" height="628" alt="Screenshot 2026-11-30 213618" src="https://github.com/user-attachments/assets/3f8889f3-b2d5-481f-8584-65b6894371b6" />
8-<img width="1421" height="91" alt="Screenshot 2026-11-30 214648" src="https://github.com/user-attachments/assets/c1d37e21-bc3f-4077-8687-d27fb8595d5e" />
9-<img width="1406" height="364" alt="Screenshot 2026-11-30 214822" src="https://github.com/user-attachments/assets/da363f70-2b97-4453-b235-c722b2f68472" />

## Usage :
```bash
make          # build all programs
make run      # build and run all programs 
make clean    # remove the compiled files
```
Run a single program: `./process_creation`, `./output_program`, `./simple_program`.

Shell exercises 2to4:
```bash
sleep 300 &            # Start a process in the background using the & operato
jobs                   # List the running background processes
ps aux | grep sleep    # find the PID
kill -STOP <PID>       # Pause a process
kill -CONT <PID>       # resume a process
kill <PID>             # Stop the process using kill
```

## Author
jana abdalziz

## License
Released under the [MIT License](LICENSE).
