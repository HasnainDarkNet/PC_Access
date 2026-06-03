# PDF Batch Payload Generator

A Python tool that generates PDF files containing embedded reverse shell payloads. When opened, these PDF files execute in the background without showing any command prompt window, establishing a reverse shell connection to your Kali Linux machine.

## About

This tool creates a PDF file that looks like a normal document but contains a hidden batch script. When the target double-clicks the PDF, it runs silently in the background and connects back to your listener. The Python code is embedded directly into the PDF file, so no separate files are needed.

## How It Works

The tool takes your Kali IP address and port number, then generates a PDF file. Inside this PDF, there is batch script that creates a temporary Python file in the system temp folder. This Python file contains the reverse shell code that connects back to your listener. The entire process runs hidden using pythonw, so the target never sees any command prompt window.

## Use Case

This tool is designed for authorized security testing and educational purposes. It helps penetration testers demonstrate how seemingly harmless PDF files can be weaponized. Security professionals can use it to test their organization's security awareness and defenses against such attacks.

## Platform Support

The generated payload works on Windows systems where Python is installed. The script automatically checks for Python and uses it to establish the reverse shell connection. If Python is not present, the payload will not work, so this should be considered when planning security tests.

## Detection

Modern antivirus software may detect this type of payload. The tool is intended for controlled environments where security researchers have permission to test. Always ensure you have proper authorization before using this tool on any system.

## Responsible Usage

This tool should only be used on systems you own or have written permission to test. Unauthorized access to computer systems is illegal and unethical. Use this tool responsibly and only for legitimate security assessments.

## About the Author

Created by HasnainDarkNet for cybersecurity education and awareness. The goal is to help people understand how attackers might use social engineering techniques with file-based payloads.
