#include <stdio.h> 

#include <stdlib.h>

// Binary tree node structure 

struct Node

 {

 int data;

struct Node* left; 

struct Node* right;

};

// Function to create a new node struct Node*

 createNode(int data) 

{ 

struct Node* newNode = (struct Node*)malloc(sizeof(struct Node)); 

newNode->data = data; 

newNode->left = newNode->right = NULL;

 return newNode; }

// Function to perform preorder traversal and store the result in a file

 void preorderTraversalToFile(struct Node* root, FILE* file)

 { 

if (root == NULL) return;

// Store the current node's data in the file
fprintf(file, "%d ", root->data);

// Recursively traverse the left subtree

preorderTraversalToFile(root->left, file);

// Recursively traverse the right subtree

preorderTraversalToFile(root->right, file);

}

int main()
 { 

// Create a binary tree 

struct Node* root = createNode(1); 

root->left = createNode(2); 

root->right = createNode(3);

 root->left->left = createNode(4); 

root->left->right = createNode(5);

 root->right->left = createNode(6); 

root->right->right = createNode(7);

// Open the file for writing

FILE* file = fopen("preorder.txt", "w");

if (file == NULL) 

{
    printf("Failed to open the file.\n");

    return 1;
}

// Perform preorder traversal and store the result in the file

preorderTraversalToFile(root, file);

// Close the file
fclose(file);


printf("Preorder traversal has been stored in the file 'preorder.txt'.\n");

return 0;

}