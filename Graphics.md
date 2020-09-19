# Graphics
Namespace For Handling Graphics

## Class
* Camera
* IndexBuffer
* Shader
* Units
* VertexBuffer

## Functions
* *void*   [AddBuffer](#addbuffer)(VertexBuffer* vbo)
* *void*   [AddBuffers](#addbuffers)(std::vector<VertexBuffer*> vertices)
* *void*   [Draw](#draw)()
* *void*   [Init](#ini)()
* *void*   [InitMVP](#initmvp)()
* *Shader* [ParseShader](#parseshader)(const std::string& file_path)
* *void*   [SetMVP](#setmvp)(int model_index)
* *void*   [UseShader](#useshader)(const std::string shader_file_path)

***

<a name="addbuffer"></a>
### AddBuffer

* Description: Adds a Vertex Buffer Object to the list of Vertex Buffer Objects
* Parameters: 
    * *VertexBuffer* **vbo** | The Vertex Buffer To Add


<a name="addbuffers"></a>
### AddBuffers

* Description: Adds a Multiple Vertex Buffer Objects to the list of Vertex Buffer Objects
* Parameters: 
    * *std::vector<VertexBuffer\*>* **vertices** | A Vector Of *VertexBuffer* To Add


<a name="draw"></a>
### Draw

* Description: Adds a Multiple Vertex Buffer Objects to the list of Vertex Buffer Objects
* Parameters: 
    * *std::vector<VertexBuffer\*>* **vertices** | A Vector Of *VertexBuffer* To Add


