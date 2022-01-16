Here you'll find links to readings, public datasets, interesting projects and organizations, and other web resources related to the content covered in this course.

## Contents
### [Public Datasets of Interest](https://github.com/mxndrwgrdnr/CYPLAN255/wiki/Public-Datasets-of-Interest)
### [Web Resources and Tutorials](https://github.com/mxndrwgrdnr/CYPLAN255/wiki/Web-Resources-and-Tutorials)

<script>
  {
  const context = DOM.context2d(w, w);
  context.canvas.style.display = "block";
  context.canvas.style.margin = "auto";
  context.lineWidth = 1.5;
  while (true) {
    const x0 = w / 2 + (performance.now() / 200 / 360 % 1 - 0.5) * r * 4;
    context.clearRect(0, 0, w, w);
    context.save();
    context.beginPath();
    context.arc(w / 2, w / 2, r, 0, 2 * Math.PI, true);
    context.stroke();
    context.clip();
    context.drawImage(image.canvas, x0, 0, r * 4, w);
    context.drawImage(image.canvas, x0 - r * 4, 0, r * 4, w);
    context.restore();
    yield context.canvas;
  }
}
</script>