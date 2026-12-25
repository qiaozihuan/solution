首先注意到 $(0,0),(N-1,N-1)$ 是一定会被经过的。

发现 $51=2+7\times 7$，这提示我们用一个 $7\times 7$ 的矩形表达出所有的信息，并再用剩下的空余位置作为校验码。

这个路径只会经过每条对角线一次，且从上一条对角线走到下一条对角线，可以走的格子的奇偶性一定不同（这里随便取什么坐标的奇偶性都行），那么我们给每条对角线都分配一个空余位置，放入所有奇数位置的异或和，这样当第二个人解码的时候，只需要判定所有奇数位置和校验码的异或和是否为零，就可以判断路径是走到了这里的奇数位置还是偶数位置。

这样就可以一路推出这条路径，然后直接根据矩阵来还原信息即可。
```cpp
#include "Bordeaux.h"
#include "Azzurro.h"
#include<bits/stdc++.h>
using namespace std;
int it[9][9],t[9][9];
int id[8][8];
std::vector<std::vector<int>> Azzurro(int N, int L, std::string S) {
    std::vector<std::vector<int>> x(N, std::vector<int>(N, 0));
    for(int i=L+1;i<=51;i++)S.push_back('A');
    int cc=0;id[0][0]=cc;x[0][0]=S[cc++]-'A';
    id[N-1][N-1]=cc;x[N-1][N-1]=S[cc++]-'A';
    for(int i=0;i<N-1;i++)
    for(int j=1;j<N;j++)id[i][j]=cc,x[i][j]=S[cc++]-'A';
    for(int i=1;i<N+N-2;i++){
        int p=(i<=7)?i:7,q=(i<=7)?0:i-7;
        int kk=0;
        while(true){
            p--;q++;p--;q++;
            if(p<0||q>7)break;
            kk^=S[id[p][q]]-'A';
        }
        x[(i<=7)?i:7][(i<=7)?0:i-7]=kk;
    }
    return x;
}
std::string Bordeaux(int N, int L, std::vector<std::vector<int>> T) {
    std::string s(L, 'A');
    int cc=0;
    T[0][0]^=1;T[N-1][N-1]^=1;
    if(L)s[0]=T[0][0]+'A';
    if(L>1)s[1]=T[N-1][N-1]+'A';
    it[0][0]=cc++;
    it[N-1][N-1]=cc++;
    for(int i=0;i<N-1;i++)
    for(int j=1;j<N;j++)it[i][j]=cc++;
    int X=0,Y=0;
    memset(t,0,sizeof(t));
    for(int i=1;i<N+N-2;i++){
        int p=(i<=7)?i:7,q=(i<=7)?0:i-7;
        int kk=T[p][q];
        t[p][q]=1;
        while(true){
            p--;q++;p--;q++;
            if(p<0||q>=N)break;
            kk^=T[p][q];
            t[p][q]=1;
        }
        if(!kk){
            if(t[X][Y+1]||Y==7)X++;
            else Y++;
        }
        else{
            if(t[X+1][Y]||Y==7)X++;
            else Y++;
        }
        T[X][Y]^=1;
    }
    for(int i=0;i<N-1;i++)
    for(int j=1;j<N;j++)
    if(it[i][j]<L)s[it[i][j]]=T[i][j]+'A';
	return s;
}
```
