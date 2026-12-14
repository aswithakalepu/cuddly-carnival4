# cuddly-carnival4
/*Project details 1.Project title: Metadata Extractor (EXIF) Domain: Cybersecurity / Digital Forensics Programming language: Python Objective: To extract and display metadata from image files.
EXIF stands for Exchangeable Image File Format. It stores information about an image, such as camera model, date, time, and sometimes GPS location.*/

pip install Pillow

from PIL import Image, ExifTags
import os

def metadata_extractor():

    print("=" * 45)
    print("       IMAGE METADATA EXTRACTOR")
    print("=" * 45)

    image_path = input("Enter image path: ").strip().strip('"')

    if not os.path.isfile(image_path):
        print("Error: Image file not found!")
        return

    try:
        image = Image.open(image_path)

        print("\n----- BASIC IMAGE INFORMATION -----")
        print("File Name:", os.path.basename(image_path))
        print("Image Format:", image.format)
        print("Image Dimensions:", image.size)
        print("Image Mode:", image.mode)
        print("File Size:", os.path.getsize(image_path), "bytes")

        print("\n----- EXIF METADATA -----")

        exif_data = image.getexif()

        if not exif_data:
            print("No EXIF metadata found.")
        else:
            for tag_id, value in exif_data.items():

                tag_name = ExifTags.TAGS.get(
                    tag_id, tag_id
                )

                print(f"{tag_name}: {value}")

        # Extract GPS information if available
        print("\n----- GPS INFORMATION -----")

        gps_data = {}

        if exif_data:
            try:
                gps_data = exif_data.get_ifd(ExifTags.IFD.GPSInfo)
            except (KeyError, AttributeError):
                gps_data = {}

        if gps_data:
            for tag_id, value in gps_data.items():
                tag_name = ExifTags.GPSTAGS.get(
                    tag_id, tag_id
                )
                print(f"{tag_name}: {value}")
        else:
            print("No GPS information available.")

        print("\nMetadata extraction completed!")

    except Exception as error:
        print("Error processing image:", error)


if __name__ == "__main__":
    metadata_extractor()
    
