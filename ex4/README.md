# Instructions

Here an example of a Bootstrap grid system with a table that incorporates the provided styling classes. The grid has two sections with different colors. The third row of the table has the mouse pointing at it. Determine the class and style type by replacing the ??? in the Javascript code.

# Reference

![Table](m2-table-exercises-grid-example.png)

# Code

```
<div class="container">
    <!-- Grid columns -->
    <div class="row">
        <!-- Grid row -->
        <div class="col-md-12" style="background-color: orange">
            <h2>Bootstrap Grid System Example</h2>
            <p>This is a sample content that demonstrates the Bootstrap grid system.</p>
        </div>
        <div class="col-md-12" style="background-color: green; padding: 20px">
            <h2>Table Example</h2>
            <table class="table  table-striped table-hover">
                <thead>
                    <tr class="table-dark">
                        <th>#</th>
                        <th>Full Name</th>
                    </tr>
                </thead>
                <tbody>
                    <tr class="table-light">
                        <td>1</td>
                        <td>John Doe</td>
                    </tr>
                    <tr class="table-light">
                        <td>2</td>
                        <td>Jane Smith</td>
                    </tr>
                    <tr>
                        <td>3</td>
                        <td>Mike Johnson</td>
                    </tr>
                </tbody>
                <tfoot class="table-light">
                    <tr>
                        <td>Footer</td>
                        <td>. . .</td>
                    </tr>
                </tfoot>
            </table>
        </div>
    </div>
</div>

```
