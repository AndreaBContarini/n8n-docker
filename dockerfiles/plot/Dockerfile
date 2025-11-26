FROM python:3.11-slim

# Install required packages
RUN pip install matplotlib numpy

# Create working directory
WORKDIR /app

# Create the Python script
RUN echo 'import matplotlib.pyplot as plt\nimport numpy as np\nimport base64\nimport io\n\n# Create x values\nx = np.linspace(-10, 10, 100)\n# Calculate y = x\ny = x\n\n# Create the plot\nplt.figure(figsize=(8, 6))\nplt.plot(x, y, "b-", linewidth=2, label="y = x")\nplt.xlabel("x")\nplt.ylabel("y")\nplt.title("Plot of y = x")\nplt.grid(True, alpha=0.3)\nplt.legend()\n\n# Save to base64 string\nbuffer = io.BytesIO()\nplt.savefig(buffer, format="pdf", bbox_inches="tight")\nbuffer.seek(0)\npdf_data = buffer.getvalue()\nbase64_string = base64.b64encode(pdf_data).decode("utf-8")\nprint(f"Base64 PDF: {base64_string}")' > plot_generator.py

# Run the script when container starts
CMD ["python", "plot_generator.py"]
