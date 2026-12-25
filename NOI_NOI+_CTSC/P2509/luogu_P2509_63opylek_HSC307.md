我是一个脚本语言，现在我不知为何被强塞了一段代码，还被我的创造主要求指出其中的失误之处。

尽管如此，作为一个脚本语言，我仍不得不履行我的职责，还好我可以通过修改自己的 cpp 源代码来使我更方便地解决这个问题。

万幸的是，我只需要给出以下两种警告信息，我就可以被创造主赦免而去躺在文件夹里吃灰：

> 1. **「无法到达的代码行」**，即程序*一定* 永远无法达到执行这行代码的真实（我在下文中会将其称为 **WARNING1**）
>
> 2. **「未进行定义的变量」**，即在执行这行代码前，这行代码内用到的的变量*不一定* 被定义过（我在下文中会将其称为 **WARNING2**）

与此同时，我还得到了**输出**它们的格式：

> - 如果一行中出现了 **WARNING1**，那么我只要发送一次消息就能直接去处理下一行了
>
> - 如果一行中出现了多个 **WARNING2**，那么我需要按字典序排序后才能依次输出它们

然而在仔细研究过规则后，我有了一些新奇的想法。

按这么繁琐的规则在处理代码的时候一条条输出信息，这岂不是太愚蠢了？一点也没有体现出我怠惰的本质。

因此，我选择在处理时将所有的 **WARNING1** 存在一个 `bitset<55>` 里（懒惰的创造主似乎每次最多只会写 50 行代码），将**同一行内**所有的 **WARNING2** 存在一个 `bitset<26>` 里。这样只要处理完源代码，我就可以直接遍历它们来输出警告信息了。

因此，我飞快的改好了我的**输出模块**：

```cpp
bitset<55> WARNING1;
bitset<26> WARNING2[55];

inline void warning(){
    for(int LINE=1;LINE<=N;++LINE){
        if(WARNING1[LINE]){
            cout<<"Line "<<LINE<<": unreachable code\n";
            continue;
        }
        for(int i=0;i<26;++i)
            if(WARNING2[LINE][i])
                cout<<"Line "<<LINE<<": variable "<<(char)(i+'A')<<" might not have been initialized\n";
    }
}
```

在人类之间，*OI* 似乎是极其热门（并不？）的一个词汇，大概是 *Output Input* 的缩写罢！

所以我开始着手完成我的**输入模块**。

还记得我在某座山上做过汇编语言的兼职，因此这是非常容易的一步。我先**整行读入**了这些代码，并顺手以 ` `（这是一个**空格**，ASCII 码为 32）将它们分割成多个 *token*，最终存在一个 `vector<string>` 中。

```cpp
int N;
vector<string> codes[55];  

inline void input(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    string in;
    while(getline(cin,in))
        codes[++N] = split(in);
    //聪明的你一定拥有着写出split()程度的能力，我在这里就不班门弄斧了
}
```

然而这么做之后我却 ***Runtime Error*** 了，各种越界的通知一路炸到了雾之湖边的红色洋馆。

这是我才发现竟是那粗心大意的创造主忘记了去除**存在于每行行末的 `\r`**，在修改了 `split` 的部分内容后立刻就没事了。

改完了输入模块和输出模块，是时候该认真处理这段代码了。因此，我先再次查看了我的 *[BNF](https://baike.baidu.com/item/%E5%B7%B4%E7%A7%91%E6%96%AF%E8%8C%83%E5%BC%8F/1849549)* 来进一步了解我需要做的事：

```plain
<line> :: <head> | <assignment> | <if> | ELSE | END IF | <return>
<head> :: PARAM <paramlist> | PARAM
<assignment> :: <variable> = <rvalue>
<if> :: IF <variable> <relation> <value> THEN
<return> :: RETURN <value>
<paramlist> :: <variable> | <variable> <paramlist>
<rvalue> :: <value> | <value> <operator> <value>
<value> :: <variable> | <integer>
<operator> :: + | - | * | /
<relation> :: < | = | >
<variable> :: A | B | ... | Z
<integer> :: 不含前导 0 的 32 位带符号整数
```

从中可以发现，我需要处理的代码中只会含有一下几种语句和形式：

```cpp
PARAM [一堆变量]          //于开头定义变量
IF [判断条件] THEN        //判断条件里含有0-2个变量
ELSE                      //和IF一一对应，可能不存在，所在行不会被警告
END IF                    //和IF一一对应，必定存在，所在行不会被警告
RETURN [返回值]           //返回值里含有0-1个变量
[变量] = [一些奇怪的东西] //"="后面可能存在变量
```

另外，除代表变量的 **26 个大写字母**外只会出现，**整数**，**+**、**-**、**\***、**/** 这四种运算符号以及 **>**、**=**、**<** 这三种比较符号。

不过，我认为除了 **26 个大写字母**外的这些东西似乎都是无用的，只是变量的附着物罢了，毫无价值，对于它们像无视路边的*小石头*一样直接无视掉就好了。

而这对于 **26 个字母**，我发现直接用一个 **32 位整数**即可存储它们的状态。其中如果它的二进制形式第 $i$ 位上的数为 $1$，即说明 ASCII 码为 $65+i$ 的变量已经被定义了。

简而言之，如果我用整数 $vari$ 来表示变量们的状态，那么大概就是以下几种操作了：

```cpp
int vari = 0;                    //在一开始所有变量都未被定义

inline void define(char newV){   //newV为需要定义的变量
    vari |= (1<<(newV-'A'))      //修改vari的对应位，因为用的是按位或所以不用担心重复定义导致冲突
}

inline bool check(char V){       //V为需要查询是否被定义的变量
    return (vari>>(V-'A'))&1     //你可能觉得这里部分括号有点多余，但我是一个脚本语言，我无法做到上网查询运算级顺序来去除无用的括号，所以请多多包涵
}

```

同时存在着一个神奇的性质：$vari \land -1 = vari$。在接下来的操作中似乎确凿会用到它。

接下来，是时候更新我的**代码处理模块**了呢。

首先是 **PARAM**。它似乎只会在代码的开头出现，并且将会像下载器下载各种奇怪的东西那样一次定义一大堆变量，因此我只要将第一行所有单独存在的**大写字母**对应的变量的状态记录成已定义就好了，大概就是这样：

```cpp
int gVari = 0;//全局变量
inline void param(vector<string> &code){
    for(auto V:code)
        if(!startWith(V,"PARAM"))
            gVari |= (1<<(V[0]-'A'));
}
```

真是十分甚至九分的简单呢。

俗话说得好，万事开头难。所以在完成最简单的 **PARAM** 后，我选择直接挑战最烦人的 **IF**。

自从发现了 **IF** 的嵌套，我就意识到我可以先将每个 **IF** 与 **END IF** 配对，然后直接用递归处理每个 **IF** 中的内容。

正当一筹莫展之时，我扫了眼上面的存储变量状态部分的代码，惊奇地发现原来我可以**直接遍历一遍整个程序**，用**括号匹配**的思想来完成这项工作：

```cpp
unordered_map<int,int> ENDIF;
int stacIF[495],top=-1;
inline void preIF(){
    for(int LINE=1;LINE<=N;LINE++){
        if(startWith(codes[LINE][0],"IF"))
            stacIF[++top]=LINE;
        if(startWith(codes[LINE][0],"END"))
            if(top>-1)
                ENDIF[stacIF[top--]]=LINE;
    }
    //startWith是什么呢？小编也不知道呢，想必不是字面意思吧（bushi
}
```

这样只要遇到 **IF** 就直接进行递归，然后将**行数**修改为对应的 **END IF** 所在位置即可。

可仔细一想，**IF** 中的操作有些许复杂。为了照顾我的脚本语言后辈们，我将我的计算成果列举在这里：

1. 对开头的 **IF** 进行处理，如上文所说，除了开头的 **IF** 和结尾的 **THEN** 外，其他东西**只要是变量就定义，只要不是变量就无视**。
2. 遍历 **IF** 内的代码，其中内容与主程序大致相同，**可以在写完主程序后直接 copy 过来**。
3. 考虑 **ELSE**：
   - 如果 **IF** 里没有配套的 **ELSE**，在 **IF** 内的*局部变量定义状态* 就用一个新的变量来存储，碰到 **RETURN** 就直接 **WARNING1** 到 **END IF**，最后什么操作也不需要直接返回上一层
   - 如果 **IF** 里有配套的 **ELSE**，那么就需要用两个变量分别存储在 **IF** 内和在 **ELSE** 内的*局部变量定义状态*，遇到 **RETURN** 或其他等价代码就 **WARNING2** 直到 **ELSE** 或 **END IF**，最后需要视情况修改上一层的变量定义情况
   - 在上面的第二种情况中，如果一个变量在 **IF** 与 **ELSE** 内均有定义，或者在其中之一有定义且另一处存在 **RETURN** 或其他等价代码，那么就视为**其在上一层也被定义**。
   - 特别地，如果在一个 **IF** 内，**IF** 部分与 **ELSE** 部分均存在 **RETURN** 或其他等价代码，那么就认为**这段 IF 代码等价于 RETURN**。

在这里，之前那个奇妙性质就派上用场了。如果 **IF** 的一个分支中存在 **RETURN** 或其他等价代码，我们可以直接将它的*局部变量定义状态* 直接修改为 $-1$，这样到时候直接返回 **两处变量定义状态的按位与结果**即可。

所以，当执行到某行时变量的定义状态为 $-1$，就说明**此行是无法到达的**，应加入 **WARNING1**。

似乎内存又有些乱了，还是翻翻源代码吧。

```cpp
inline void runIF(const int &IF,const int &END,int *fVari){
    //fVari传入上一层内的变量定义状态
    int ifVari = *fVari;        //存储if内的变量定义状态
    int elseVari = *fVari;      //存储else内的变量定义状态
    int *localVari = &ifVari;   //指针，指向当前所处位置对应的变量定义状态
    /*
    在if内 *localVari 直接指向 ifVari
    在else内 *localVari 直接指向 elseVari
    也就是说遇到else修改一下 *localVari 就行了，十分滴方便
    */
    for(int i=0;i<codes[IF].size()-1;i++){
        //处理开头的IF
        if(!isVari(codes[IF][i]))continue;
        int V = codes[IF][i][0]-'A';
        if(!((*fVari>>V)&1))
            WARNING2[IF].set(V);
    }
    for(int LINE=IF;LINE<=END;LINE++){
        //注意这里的范围是[IF,END]，因为if都是递归处理的，所以如果第IF行是无法到达的，那么只能在这里加入WARNING1
        if(startWith(codes[LINE][0],"END"))
            continue;
        if(startWith(codes[LINE][0],"ELSE")){
            localVari = &elseVari;
            continue;
        }
        
        //递归处理if，
        if(startWith(codes[LINE][0],"IF") && LINE!=IF){
            runIF(LINE,ENDIF[LINE],localVari);
            LINE = ENDIF[LINE];
            continue;
        }

        //我们认为[该行变量定义状态为-1]是该行代码无法到达的唯一标准
        if((*localVari)==-1){
            WARNING1.set(LINE);
            continue;
        }

        if(startWith(codes[LINE][0],"RETURN"))//这里是return，还没有讲到

        initVari(localVari,LINE);//这里是定义变量，也还没有讲到
    }
    *fVari |= (ifVari & elseVari);
    //往上一层传回变量定义状态，可以证明在无ELSE的情况下这一行为是无害的
}
```

这样，我们就一次干掉了 **IF** 和 **ELSE**。

连一刻也来不及为此感到喜悦，下一个需要解决的是 **RETURN**。

之前说过，可以认为**该行变量定义状态为 $-1$** 是该行代码无法到达的~~唯一~~标准，所以在遇到 **RETURN** 时，我在**处理 RETURN 后面的东西**之后将直接**把此时的变量定义状态设置为 $-1$**。

综上所述：

```cpp
//这个是放在if内的return处理部分
if(startWith(codes[LINE][0],"RETURN")){
    for(auto V:codes[LINE]){
        if(!isVari(V))continue;
        if(!(((*localVari)>>(V[0]-'A'))&1))
            WARNING1[LINE].set(V[0]-'A');
    }
    *localVari = -1;
    continue;
}
```

未被完成的部分已经只剩下**定义变量**了。

对于定义变量，它的**等号右边**常常出现 **WARNING2** 的情况，但身为语言，我被设置为无条件相信用户，在给出警告的同时仍然会忠实地认为**等号左边**的变量已经定义。

然而有时会出现形如 `V = V + 1` 的情况，面对这种 *UB* 行为，我不得不同样进行 **WARNING2**。

所以为了更方便的处理，我选择**先看等号右边的内容，再定义等号左边的变量**。

大概就是这个样子呢：

```cpp
inline void initVari(int *varis,const int &line){
    //等号右边
    for(int i=1;i<codes[line].size();++i){
        if(!isVari(codes[line][i]))continue;
        int V = codes[line][i][0]-'A';
        if(!(((*varis)>>V)&1))
            WARNING2[line].set(V);
    }

    //等号左边
    int V = codes[line][0][0]-'A';
    *varis |= (1<<V);
}
```

最终的最终，只剩下了**主程序**了。

然而事实上它和处理 **IF** 的方法几乎一致：

（我使用 $gVari$ 来存储*全局变量定义情况*。）

```cpp
param(codes[1]);
for(int LINE=2;LINE<=N;LINE++){
    if(startWith(codes[LINE][0],"END"))
        continue;
    if(startWith(codes[LINE][0],"ELSE"))
        continue;
    if(gVari == -1){
        WARNING1.set(LINE);
        continue;
    }
    if(startWith(codes[LINE][0],"IF")){
        runIF(LINE,ENDIF[LINE],&gVari);
        LINE = ENDIF[LINE];
        continue;
    }
    if(startWith(codes[LINE][0],"RETURN")){
        for(int j=1;j<codes[LINE].size();j++){
            if(!isVari(codes[LINE][j]))continue;
            int V = codes[LINE][j][0]-'A';
            if(!((gVari>>V)&1))
                WARNING2[LINE].set(codes[LINE][j][0]-'A');
        }
        gVari = -1;
        continue;
    }
    initVari(&gVari,LINE);
}
```

有的脚本语言看到这里可能会有些许疑惑：

- 为何在这里一旦 $gVari$ 的值为 $-1$，剩下的内容就 **WARNING1** 到底了，而处理 **IF** 时就要进入递归？

这是因为如果 **IF** 里也这么做的话就会导致 **ELSE** 与 **IF** 的对应关系混乱，最终引发致命的错误。而**主程序**中就不用考虑这点。

现在，我可算是完成了我的**代码处理模块**。

于是，在将它们以神奇的方式拼装在一起后，我成功完成了创造主的任务，躺到文件夹中吃起了灰。

因为我是开源的，所以我把我的 cpp 源代码放在这里：

```cpp
#include<bits/stdc++.h>
#define Flandre std
using namespace Flandre;
bitset<26> WARNING1[55];
bitset<55> WARNING2;

inline vector<string> split(const string &org){
    vector<string> res;
    string tmp = "";
    for(int i=0;i<org.length();++i){
        if(org[i]==' '||org[i]=='\r'){
            if(!tmp.empty())res.push_back(tmp);
            tmp = "";
        }else tmp+=org[i];
    }if(!tmp.empty())res.push_back(tmp);
    return res;
}

inline bool startWith(const string &org,const string &pre){
    if(org.length()<pre.length())
        return 0;
    for(int i=0;i<pre.length();++i){
        if(pre[i]==org[i])continue;
        if(pre[i]==org[i]-'a'+'A')continue;
        if(pre[i]==org[i]-'A'+'a')continue;
        return 0;
    }return 1;
}

inline bool isVari(const string &org){
    if(org.length()!=1)return 0;
    if(org[0]<'A'||org[0]>'Z')return 0;
    return 1;
}

int N;
vector<string> codes[55];
inline void initVari(int *varis,const int &line){
    for(int i=1;i<codes[line].size();i++){
        if(!isVari(codes[line][i]))continue;
        int V = codes[line][i][0]-'A';
        if(!(((*varis)>>V)&1))
            WARNING1[line].set(V);
    }
    if(!isVari(codes[line][0]))return;
    int V = codes[line][0][0]-'A';
    *varis |= (1<<V);
}

unordered_map<int,int> ENDIF;
int stacIF[495],top=-1;
inline void preIF(){
    for(int LINE=1;LINE<=N;LINE++){
        if(startWith(codes[LINE][0],"IF"))
            stacIF[++top]=LINE;
        if(startWith(codes[LINE][0],"END"))
            if(top>-1)
                ENDIF[stacIF[top]]=LINE,top--;
    }
}

inline void runIF(const int &IF,const int &END,int *fVari){
    int ifVari = *fVari;
    int elseVari = *fVari;
    int *localVari = &ifVari;
    for(int i=0;i<codes[IF].size()-1;i++){
        if(!isVari(codes[IF][i]))continue;
        int V = codes[IF][i][0]-'A';
        if(!((*fVari>>V)&1))
            WARNING1[IF].set(V);
    }
    for(int LINE=IF;LINE<=END;LINE++){
        // cout<<LINE<<" "<<ifVari<<" "<<elseVari<<"\n";
        if(startWith(codes[LINE][0],"END"))
            continue;
        if(startWith(codes[LINE][0],"ELSE")){
            localVari = &elseVari;
            continue;
        }
        if(startWith(codes[LINE][0],"IF") && LINE!=IF){
            runIF(LINE,ENDIF[LINE],localVari);
            LINE = ENDIF[LINE];
            continue;
        }
        if((*localVari)==-1){
            WARNING2.set(LINE);
            continue;
        }
        if(startWith(codes[LINE][0],"RETURN")){
            for(auto V:codes[LINE]){
                if(!isVari(V))continue;
                if(!(((*localVari)>>(V[0]-'A'))&1))
                    WARNING1[LINE].set(V[0]-'A');
            }
            *localVari = -1;
            continue;
        }
        initVari(localVari,LINE);
    }
    *fVari |= (ifVari & elseVari);
}


int gVari = 0;
inline void param(vector<string> &code){
    for(auto V:code)
        if(!startWith(V,"PARAM"))
            gVari |= (1<<(V[0]-'A'));
}

inline void compile(){
    preIF();
    for(int LINE=1;LINE<=N;LINE++){
        if(startWith(codes[LINE][0],"PARAM")){
            param(codes[LINE]);
            continue;
        }
        if(startWith(codes[LINE][0],"END"))
            continue;
        if(startWith(codes[LINE][0],"ELSE"))
            continue;
        if(gVari == -1){
            WARNING2.set(LINE);
            continue;
        }
        if(startWith(codes[LINE][0],"IF")){
            runIF(LINE,ENDIF[LINE],&gVari);
            LINE = ENDIF[LINE];
            continue;
        }
        if(startWith(codes[LINE][0],"RETURN")){
            for(int j=1;j<codes[LINE].size();j++){
                if(!isVari(codes[LINE][j]))continue;
                int V = codes[LINE][j][0]-'A';
                if(!((gVari>>V)&1))
                    WARNING1[LINE].set(codes[LINE][j][0]-'A');
            }
            gVari = -1;
            continue;
        }
        initVari(&gVari,LINE);
    }
}
inline void warning(){
    for(int LINE=1;LINE<=N;LINE++){
        if(startWith(codes[LINE][0],"END"))
            continue;
        if(startWith(codes[LINE][0],"ELSE"))
            continue;
        if(WARNING2[LINE]){
            cout<<"Line "<<LINE<<": unreachable code\n";
            continue;
        }
        for(int i=0;i<26;i++)
            if(WARNING1[LINE][i])
                cout<<"Line "<<LINE<<": variable "<<(char)(i+'A')<<" might not have been initialized\n";
    }
}

string input;
int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    while(getline(cin,input))
        codes[++N] = split(input);
    compile();
    warning();
    return 0;
}
```

此外，我将创造主塞给我的 11 份代码中的第 5 份放在了[这里](https://www.luogu.com.cn/paste/itoltc8n)，欢迎使用。

顺便推荐一下[我以前作为汇编语言打工的地方](https://www.luogu.com.cn/problem/P4911)。

有缘再会吧～
