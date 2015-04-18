###解析JSON文件

    #include <libjsn.h>
    #include <stdio.h>
    #include <stdlib.h>


    int main(int argc, char *argv[])
    {
        JSONNode *root = json_loads_from_file("./1.json");
        if(root==NULL){
            printf("fail to load 1.json\n");
            return -1;
        }
        char *string=json_node_to_string(root);
        printf("%s\n",string);
        free(string);
        json_node_free(root);
        return 0;
    }

###1.json内容


    {
        "hello":1,
        "world":["a","b","c"],

        "unix":{
            "birthday":0,
            "version":5,
            "motherland":"bell"
        },
        "good":null
    }

###运行结果

    {"hello": 1, "world": ["a", "b", "c"], "unix": {"birthday": , "version": 5, "motherland": "bell"}, "good": null}