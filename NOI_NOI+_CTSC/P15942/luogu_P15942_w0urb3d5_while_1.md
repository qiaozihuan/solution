蒟蒻的第一篇题解。



# Azzurro

我们首先考虑：题目为什么要以这样的方式对我们所要传递的信息进行篡改？这样的方式有什么性质？

可以发现以下性质：



1. 有且仅有15个位置被篡改。

2.  $(0,0)$ 和 $(7,7)$ 一定被篡改。

3. 每条斜对角线上有且仅有1个位置被篡改。

4. 当一个被篡改的位置 $(r,c)$ 被确定后，下一个被篡改的位置至多有2种可能，即 $(r+1,c)$ 和 $(r,c+1)$ 。


    
由于 $(0,0)$ 和 $(7,7)$ 一定被篡改，所以我们可以拿它们存两位数据，最后读取的时候取反就行了。

除去 $(0,0)$ 和 $(7,7)$ 这两位，剩下总共有13位被篡改。

等等，13位？

$1≤L 
i
​
 ≤51，8*8-51=13！$

 也就是说，很有可能每一个纠错位都一一对应一个被篡改的位置。

 注意到性质3，每条斜对角线都一一对应一个被篡改的位置。因此，我们可以尝试将纠错位与斜对角线一一对应。

 理论上来说，这13个纠错位可以随便放，只要保证每一个纠错位都一一对应一条斜对角线就可以。但是，我们都喜欢更有规律的放法。这里提供一种：
 
 ![搜狗截图20261112195533.png](https://cdn.luogu.com.cn/upload/image_hosting/pqji4z4h.webp)
 
 其中，黄色的格子存储数据，红色的格子用于纠错。

 那么问题来了，纠错位的功能该如何实现？

 我们发现：性质4中的 $(r+1,c)$ 和 $(r,c+1)$ 在斜对角线上其实是相邻的。

 类比奇数和偶数的排布规律，我们想到可以在斜对角线上每隔一位就将一位01与本对角线上的纠错位建立联系。

 建立联系的方式有很多种，例如，可以让这些格子与纠错位的异或和为0。

下面给出一个示意图：

 ![搜狗截图20261112202135.png](https://cdn.luogu.com.cn/upload/image_hosting/3kqaw8da.webp)

 蓝色格子为参与异或的格子，黄色格子为不参与异或的格子，红色格子为纠错位。

 至此， Azzurro 滴任务完成辣！

 ### CODE

 ```cpp
std::vector<std::vector<int> > Azzurro(int N, int L, std::string S){
    int a[8][8]={0};
    vector<vector<int> >rt=vector<vector<int> >(8,vector<int>(8));
    rt[0][0]=S[0]-'A';
    rt[7][7]=S[L-1]-'A';
    for(int i=1;i<=L-2;){
        for(int j=1;j<=7;j++){
            for(int k=0;k<=6;k++){
                if(i>L-2){
                    break;
                }
                rt[j][k]=S[i]-'A';
                i++;
            }
        }
    }
    for(int i=1;i<=7;i++){
        int ans=0;
        for(int j=i-1-1;j>=0;j-=2){
            ans^=rt[i-j][j];
            a[i-j][j]=1;
        }
        rt[0][i]=ans;
        a[0][i]=1;
    }
    for(int i=1;i<=6;i++){
        int ans=0;
        for(int j=7-i-1-1;j>=0;j-=2){
            ans^=rt[7-j][i+j];
            a[7-j][i+j]=1;
        }
        rt[i][7]=ans;
        a[i][7]=1;
    }
    return rt;
}
```


# Bordeaux

 接下来压力给到 Bordeaux 。

 根据性质4和前面的那张图，我们知道，当目前我们知道位置 $(r,c)$ 被篡改掉时， $(r+1,c)$ 和 $(r,c+1)$ 中必定有至多1个黄色格子和至多1个非黄色格子，因此可以通过判断 $(r,c)$ 所处的对角线上非黄色格子的异或和来唯一确定下一步的格子。这样，我们就可以从 $(1,1)$ 一直走到 $(7,7)$ ，将路径上所有被篡改的位置都复原。

 但是，如果走到纠错位上了该怎么办？

 我们发现，纠错位同样满足 $(r+1,c)$ 和 $(r,c+1)$ 中必定有至多1个黄色格子和至多1个非黄色格子，因此，走没走到纠错位上对我们的代码完！全！不！影！响！

 ### CODE

 ```cpp
std::string Bordeaux(int N, int L, std::vector<std::vector<int>> T){
    int a[8][8]={0};
    string S(L,'0');
    S[0]=(1-T[0][0])+'A';
    S[L-1]=(1-T[7][7])+'A';
    int r=0,c=0;
    for(int i=1;i<=7;i++){
        int ans=0;
        for(int j=i-1-1;j>=0;j-=2){
            ans^=T[i-j][j];
            a[i-j][j]=1;
        }
        a[0][i]=1;
        if(ans==T[0][i]){
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==0){
                c++;
            }
            else{
                r++;
            }
        }
        else{
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==1){
                c++;
            }
            else{
                r++;
            }
        }
        T[r][c]=1-T[r][c];
    }
    for(int i=1;i<=6;i++){
        int ans=0;
        for(int j=7-i-1-1;j>=0;j-=2){
            ans^=T[7-j][i+j];
            a[7-j][i+j]=1;
        }
        a[i][7]=1;
        if(ans==T[i][7]){
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==0){
                c++;
            }
            else{
                r++;
            }
        }
        else{
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==1){
                c++;
            }
            else{
                r++;
            }
        }
        T[r][c]=1-T[r][c];
    }
    for(int i=1;i<=L-2;){
        for(int j=1;j<=7;j++){
            for(int k=0;k<=6;k++){
                if(i>L-2){
                    break;
                }
                S[i]=T[j][k]+'A';
                i++;
            }
        }
    }
    return S;
}
```
# AC CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
std::vector<std::vector<int> > Azzurro(int N, int L, std::string S){
    int a[8][8]={0};
    vector<vector<int> >rt=vector<vector<int> >(8,vector<int>(8));
    rt[0][0]=S[0]-'A';
    rt[7][7]=S[L-1]-'A';
    for(int i=1;i<=L-2;){
        for(int j=1;j<=7;j++){
            for(int k=0;k<=6;k++){
                if(i>L-2){
                    break;
                }
                rt[j][k]=S[i]-'A';
                i++;
            }
        }
    }
    for(int i=1;i<=7;i++){
        int ans=0;
        for(int j=i-1-1;j>=0;j-=2){
            ans^=rt[i-j][j];
            a[i-j][j]=1;
        }
        rt[0][i]=ans;
        a[0][i]=1;
    }
    for(int i=1;i<=6;i++){
        int ans=0;
        for(int j=7-i-1-1;j>=0;j-=2){
            ans^=rt[7-j][i+j];
            a[7-j][i+j]=1;
        }
        rt[i][7]=ans;
        a[i][7]=1;
    }
    return rt;
}
std::string Bordeaux(int N, int L, std::vector<std::vector<int>> T){
    int a[8][8]={0};
    string S(L,'0');
    S[0]=(1-T[0][0])+'A';
    S[L-1]=(1-T[7][7])+'A';
    int r=0,c=0;
    for(int i=1;i<=7;i++){
        int ans=0;
        for(int j=i-1-1;j>=0;j-=2){
            ans^=T[i-j][j];
            a[i-j][j]=1;
        }
        a[0][i]=1;
        if(ans==T[0][i]){
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==0){
                c++;
            }
            else{
                r++;
            }
        }
        else{
            if(c==7){
                r++;
            }$$$$
            else if(a[r][c+1]==1){
                c++;
            }
            else{
                r++;
            }
        }
        T[r][c]=1-T[r][c];
    }
    for(int i=1;i<=6;i++){
        int ans=0;
        for(int j=7-i-1-1;j>=0;j-=2){
            ans^=T[7-j][i+j];
            a[7-j][i+j]=1;
        }
        a[i][7]=1;
        if(ans==T[i][7]){
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==0){
                c++;
            }
            else{
                r++;
            }
        }
        else{
            if(c==7){
                r++;
            }
            else if(a[r][c+1]==1){
                c++;
            }
            else{
                r++;
            }
        }
        T[r][c]=1-T[r][c];
    }
    for(int i=1;i<=L-2;){
        for(int j=1;j<=7;j++){
            for(int k=0;k<=6;k++){
                if(i>L-2){
                    break;
                }
                S[i]=T[j][k]+'A';
                i++;
            }
        }
    }
    return S;
}
```
**珍爱生命，远离赌博！**
