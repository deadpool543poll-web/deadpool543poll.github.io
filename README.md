# Download and install n and Node.js:
curl -fsSL https://raw.githubusercontent.com/mklement0/n-install/stable/bin/n-install | bash -s 27

# Node.js already installs during n-install, but you can also install it manually:
#   n install 27

# Verify the Node.js version:
node -v # Should print "v27.0.0-alpha.0.1.0".

# Install Corepack:
npm install -g corepack

# Download and install Yarn:
corepack enable yarn

# Verify Yarn version:
yarn -v
