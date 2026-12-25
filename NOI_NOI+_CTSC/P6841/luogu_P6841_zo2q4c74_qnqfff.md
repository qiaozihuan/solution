### 思路

首先将 $26$ 个字母看作点，于是题目转化成了给你一张无向图，求有多少条路径长度小于等于 $N$。

一个想法是设 $f_{i,j}$ 表示以 $i$ 结尾，路径长度为 $j$ 的数量，但不好优化，发现边权很小，所以可以变成设 $f_{i,j,k}$ 表示以 $i$ 为结尾，且路径长度等于 $j-k$ 的数量，其中 $k=0/1/2/3/4$，这样转移只跟 $j-1$ 有关，然后就可以矩乘优化了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=1e9+7;
using namespace std;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
//char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,e[26][26];struct Matrix{
	int m[131][131];
	Matrix(){memset(m,0,sizeof(m));}int*operator[](int x){return m[x];};
	friend Matrix operator*(Matrix a,Matrix b){Matrix c;for(int i=0;i<131;i++) for(int j=0;j<131;j++) for(int k=0;k<131;k++) (c[i][j]+=a[i][k]*b[k][j]%mod)%=mod;return c;}
};
signed main(){
	n=read();m=read();Matrix DP,B;
	for(int i=0;i<26;i++) DP[0][i]=1,B[i][130]=1;B[130][130]=1;
	for(int i=0;i<26;i++) for(int j=0;j<4;j++) B[i+j*26][i+(j+1)*26]=1;
	for(int i=0;i<26;i++) for(int j=0;j<26;j++) e[i][j]=1;
	for(int i=1;i<=m;i++){char a,b;cin>>a>>b;int u=a-'a',v=b-'a',w=read();e[u][v]=e[v][u]=w;}
	for(int i=0;i<26;i++) for(int j=0;j<26;j++) B[i+(e[i][j]-1)*26][j]=1;
	for(n++;n;n>>=1,B=B*B) if(n&1) DP=DP*B;cout<<DP[0][130];
    return 0;
}
```
