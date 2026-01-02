# A smart script that converts spoken English commands into system actions.
import speech_recognition as sr
import os

def listen_and_execute():
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        print("🎙️ Listening for command (e.g., 'open notepad', 'shutdown')...")
        audio = recognizer.listen(source)

    try:
        command = recognizer.recognize_google(audio).lower()
        print(f"🗣️ You said: {command}")
        
        if "notepad" in command:
            os.system("notepad.exe")
        elif "calculator" in command:
            os.system("calc.exe")
        else:
            print("⚠️ Command not recognized.")
            
    except Exception as e:
        print(f"❌ Error: {e}")

if __name__ == "__main__":
    listen_and_execute()
    
