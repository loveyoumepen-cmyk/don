# don
#hack whatsapp
#!/usr/bin/env python3
"""
WhatsApp Backup Analysis Tool (Authorized Security Testing Only)
For educational purposes and authorized penetration testing
"""
import os
import sqlite3
import hashlib
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend
import base64

class WhatsAppBackupAnalyzer:
    def __init__(self, backup_path):
        """
        Initialize the analyzer with path to WhatsApp backup
        """
        self.backup_path = backup_path
        self.db_connection = None
    
    def connect_to_backup(self):
        """
        Connect to WhatsApp backup database
        """
        try:
            # Copy database to avoid locking original file
            self.db_connection = sqlite3.connect(f"file:{self.backup_path}?mode=ro", uri=True)
            return True
        except Exception as e:
            print(f"Failed to connect to backup: {e}")
            return False
    
    def extract_user_info(self):
        """
        Extract user information from backup
        """
        if not self.db_connection:
            return None
            
        try:
            cursor = self.db_connection.cursor()
            # Query to extract user information
            cursor.execute("SELECT jid, display_name FROM wa_contacts LIMIT 10")
            users = cursor.fetchall()
            return users
        except Exception as e:
            print(f"Error extracting user info: {e}")
            return None
    
    def analyze_message_patterns(self):
        """
        Analyze messaging patterns in backup
        """
        if not self.db_connection:
            return None
            
        try:
            cursor = self.db_connection.cursor()
            # Query to analyze message patterns
            cursor.execute("""
                SELECT key_remote_jid, COUNT(*) as message_count 
                FROM message 
                GROUP BY key_remote_jid 
                ORDER BY message_count DESC 
                LIMIT 10
            """)
            patterns = cursor.fetchall()
            return patterns
        except Exception as e:
            print(f"Error analyzing patterns: {e}")
            return None

def main():
    # Configuration - Update paths for your testing environment
    BACKUP_PATH = "/path/to/whatsapp.backup"  # Replace with actual backup path
    
    # Initialize analyzer
    analyzer = WhatsAppBackupAnalyzer(BACKUP_PATH)
    
    # Connect to backup
    if analyzer.connect_to_backup():
        print("[+] Successfully connected to WhatsApp backup")
        
        # Extract user information
        users = analyzer.extract_user_info()
        if users:
            print("[+] User Information Found:")
            for user in users:
                print(f"    JID: {user[0]}, Name: {user[1]}")
        
        # Analyze messaging patterns
        patterns = analyzer.analyze_message_patterns()
        if patterns:
            print("[+] Message Patterns:")
            for pattern in patterns:
                print(f"    Chat: {pattern[0]}, Messages: {pattern[1]}")
    else:
        print("[-] Failed to connect to backup")

if __name__ == "__main__":
    main()
