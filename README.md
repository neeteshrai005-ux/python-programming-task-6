# python-programming-task-6.   from pytube import YouTube
import os

def download_video(url, destination_folder):
    """
    Download a YouTube video.

    Args:
        url (str): The URL of the YouTube video.
        destination_folder (str): The folder where the video will be saved.

    Returns:
        None
    """
    try:
        # Create a YouTube object
        yt = YouTube(url)

        # Get the highest resolution stream
        stream = yt.streams.get_highest_resolution()

        # Download the video
        stream.download(destination_folder)

        print(f"Video '{yt.title}' downloaded successfully!")

    except Exception as e:
        print(f"Error downloading video: {e}")

def main():
    # Ask the user for the video URL
    url = input("Enter the YouTube video URL: ")

    # Ask the user for the destination folder
    destination_folder = input("Enter the destination folder (default: current directory): ")
    if not destination_folder:
        destination_folder = os.getcwd()

    # Check if the destination folder exists
    if not os.path.exists(destination_folder):
        os.makedirs(destination_folder)

    # Download the video
    download_video(url, destination_folder)

if __name__ == "__main__":
    main()
