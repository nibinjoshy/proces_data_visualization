# How to Create sample_pfd.png

Since the PFD file needs to be generated from the actual application, here's how to create your own sample PFD:

## Steps:

1. Open `index.html` in your browser
2. From the Equipment Palette on the left, drag and drop:
   - 1 Feed (green)
   - 1 Reactor (red cylinder)
   - 1 Separator (blue)
   - 1 Product (blue)
   
3. Arrange them in a simple flow:
   ```
   Feed → Reactor → Separator → Product
   ```

4. Click on equipment to create stream connections

5. Label streams:
   - S-001: Feed to Reactor
   - S-002: Reactor to Separator  
   - S-003: Separator to Product

6. Click "💾 Save PFD" button

7. Save the file as `sample_pfd.png`

8. This PNG file will contain:
   - The visual diagram
   - Embedded JSON data with all equipment positions
   - Stream connections and labels

## To Use the Sample PFD:

1. Click "📁 Load PFD" 
2. Select `sample_pfd.png`
3. Your PFD will be fully restored with all equipment and connections
4. Upload CSV data to individual streams to start monitoring

## Note:

The saved PNG file can be shared with others, and they can load it directly into the application. All configuration is embedded in the PNG file using PNG text chunks (tEXt).
