# vncserver
# ===== Termux VNC + XFCE Setup Script =====

# Update packages
pkg update -y && pkg upgrade -y

# Install desktop environment and VNC server
pkg install xfce4 tigervnc -y

# Create VNC configuration directory if not exists
mkdir -p ~/.vnc

# Create or overwrite xstartup file
cat > ~/.vnc/xstartup << 'EOF'
#!/data/data/com.termux/files/usr/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb $HOME/.Xresources
startxfce4 &
EOF

# Make xstartup executable
chmod +x ~/.vnc/xstartup

# Kill any old VNC sessions
vncserver -kill :1 > /dev/null 2>&1

# Start a new VNC session on display :1
vncserver :1

# Display helpful info
echo ""
echo "✅ VNC server started successfully!"
echo "📍 Connect in VNC Viewer app to: localhost:1"
echo "👉 Default resolution: 1024x600 (you can change it with: vncserver -geometry 1280x720 :1)"
echo ""
echo "If you still see a black screen, check: ~/.vnc/*.log"
