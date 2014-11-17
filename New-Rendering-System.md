This is a sketch of the minimalistic new rendering system.

	#ifndef GLH_H
	#define GLH_H

	#ifdef __cplusplus
	extern "C" {
	#endif

	#include <GL/glew.h>

	// TODO let this be the API and create multiple implementations for the different OpenGL versions. And link to them as different DLLs at runtime
	// TODO implement doxygen

	/** The version of OpenGL. */
	#define OGLV (atof((const GLchar*) glGetString(GL_VERSION)))

	// 110, TODO remove "#version 120\n" from GLSL for it to be ALOT more flexible
	#define GLSL(...) "#version 120\n" #__VA_ARGS__

	#define BUFFER_OFFSET(i) ((char *)NULL + (i))

	#ifdef _DEBUG
	#define GL_CHECK(stmt) do { stmt; GLenum err = glGetError(); if (err != GL_NO_ERROR) { printf("OpenGL error %08x, at %s:%i - for %s\n", err, fname, line, #stmt); abort(); } } while(0)
	#else
	#define GL_CHECK(stmt) stmt
	#endif

	/* SHADER PROGRAM */

	// TODO hashtable for attrib location in program macro lookup
	// struct program { GLuint id; }; // maybe dont use struct as the shaders gets deleted immediatlelty after linking leaving only the id which doesn't need to be stored in struct

	// TODO add support for geometry shaders
	/** Links the program. */
	GLuint create_program(const GLchar *vertexShader, const GLchar *fragmentShader);

	GLuint compile_shader(GLenum type, const GLchar *source, GLint *status);

	/** Need to free return value. */
	GLchar * getProgramInfoLog(GLuint program);

	/* MESH */

	struct mesh { GLint vbo, ibo; };

	struct mesh * create_mesh();

	void destroy_mesh(struct mesh *mesh);

	#ifdef __cplusplus
	}
	#endif

	#endif
