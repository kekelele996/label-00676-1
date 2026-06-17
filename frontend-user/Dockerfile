# Use Nginx Alpine for lightweight static serving
FROM nginx:alpine

# Copy the HTML file to Nginx's default public directory
# The browser will load index.html by default
COPY index.html /usr/share/nginx/html/index.html

# Expose port 80 based on the requirement (mapped to 8081 in compose)
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
