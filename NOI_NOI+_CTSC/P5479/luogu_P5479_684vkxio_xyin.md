## PART 1

改掉惯性思维，某些时候字符串也可以用 DP。

设 $f_{i,j}$ 表示 $S$ 中第 $i$ 个字符匹配到了 $T$ 中的第 $j$ 个字符需要的最小操作数。则可以根据插入、删除、修改去转移，如下：

* insert：$f_{i,j}=\min(f_{i,j},f_{i,j-1}+1)$ 

* delet：$f_{i,j}=\min(f_{i,j},f_{i-1,j}+1)$

* modify：$f_{i,j}=\min(f_{i,j},f_{i-1,j-1}+(s_i\neq s_j))$

初始化 $f_{0,i}(0\le i\le |T|)=i,f_{i,0}(0\le i\le |S|)=i$，含义为添加/删除 $i$ 个字符。时间复杂度 $O(n^2)$，不足以通过本题。

## PART 2

观察发现 $k$ 很小，转态设计由 $k$ 入手（就当长见识了），设 $f_{i,j}$ 表示当前的操作数为 $i$，$S$ 增加的长度为 $j$ 时 $S$ 所能匹配到的最大位置，也就是 $S$ 的前 $f_{i,j}$ 匹配到了 $T$ 的前 $f_{i,j}+j$ 位。

考虑做完 $i$ 次操作后往外延伸，可以延伸的即为 $S$ 的一个后缀和 $T$ 的一个后缀的 LCP（最长公共前缀），即为：
        
$$f_{i,j}\leftarrow f_{i,j}+\text{LCP}(S[f_{i,j}+1:|S|],T[f_{i,j}+j+1:|T|])$$

然后我们再来考虑插入、删除、修改操作的转移，这里写的是刷表容易理解：

* insert：$f_{i+1,j+1}=\max(f_{i+1,j+1},f_{i,j})$
        
    操作数 $i+1$，$S$ 增加的长度 $j+1$ 很好理解，此时插入了一个字符，实际上 $S$ 中匹配上的长度还是不变的。

* delet：$f_{i+1,j-1}=\max(f_{i+1,j-1},f_{i,j}+1)$

    同样的操作数 $+1$，增加的长度 $-1$，此时即使删除了一个数但是实际上 $S$ 中匹配上的长度多了 $1$。

* modify：$f_{i+1,j}=\max(f_{i+1}{j},f_{i,j}+1)$

    同样的操作数 $+1$，但是增加的长度不变，此时修改一个数，$S$ 中匹配上的长度 $+1$。

注意实现时 $j\in [0,2\times k]$ 是因为由于有删除操作我们 $S$ 增加的长度可能为负，所以全体 $+k$ 作为偏移量，写代码时记得判断边界情况。

枚举 $T$ 串中的起始节点 $l(1\le l\le |T|)$，跑一遍 DP，对于每个 $j$ 得出 $S$ 中的匹配长度为 $|S|$ 时所需的最小操作数。求 LCP 的时候可以用二分 + hash，总时间复杂度为 $O(nk^2\log n)$，其中 $n$ 为 $T$ 串的长度。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int N=10;
const int base=233;
const int maxn=1e5+5;
const int INF=1e9+7;
int read(int x=0,bool f=1,char c=0){
    while (!isdigit(c=getchar())) f=c^45;
    while (isdigit(c)) x=(x<<1)+(x<<3)+(c^48),c=getchar();
    return f?x:-x;
}
char s[maxn],t[maxn];
int f[N][N<<1],res;
ull p[maxn],ha[maxn][2];
int ans[maxn],m,len1,len2;
void init(){//初始化 hash 数组
    p[0]=1;len1=strlen(s+1);
    len2=strlen(t+1);
    for (int i=1;i<=5e4;i++)
        p[i]=p[i-1]*base;
    for (int i=1;i<=len1;i++)
        ha[i][0]=ha[i-1][0]*base+s[i];
    for (int i=1;i<=len2;i++)
        ha[i][1]=ha[i-1][1]*base+t[i];
}
ull get(int l,int len,int o){
    return ha[l+len][o]-ha[l][o]*p[len];
}
bool check(int st1,int st2,int len){
    if (len==0) return 1;
    return get(st1,len,0)==get(st2,len,1);
}
int lcp(int st1,int st2){//二分求 LCP
    int l=0,r=min(len1-st1,len2-st2);
    while (l<r){
        int mid=(l+r)>>1;
        if (check(st1,st2,mid)){
            l=mid;
            if (l==r-1){
                if (check(st1,st2,r)) return r;
                else return l;
            }
        }
        else r=mid-1;
    }
    return l;
}
void dp(int l){
    for (int i=0;i<=m;i++)
        for (int j=0;j<=m*2;j++)
            f[i][j]=-INF;
    f[0][m]=0;//初始化
    for (int i=0;i<=m;i++)
        for (int j=0;j<=2*m;j++)
            if(f[i][j]>=0&&f[i][j]+j-m>=0&&l-1+f[i][j]+j-m<=len2){
                f[i][j]=f[i][j]+lcp(f[i][j],l-1+f[i][j]+j-m);//由后缀的 LCP 转移
                if (j) f[i+1][j-1]=max(f[i+1][j-1],f[i][j]+(f[i][j]!=len1));//delet
                f[i+1][j]=max(f[i+1][j],f[i][j]+(f[i][j]!=len1));//modify
                f[i+1][j+1]=max(f[i+1][j+1],f[i][j]);//insert
            }
    for (int j=0;j<=2*m;j++)
        for (int i=0;i<=m;i++)
            if (f[i][j]==len1&&len1+j-m>0&&l-1+len1+j-m<=len2)
                {++ans[i];break;}//找到最小答案时跳出循环
                //此时 T 匹配的区间为 [l,l-1+len1+j-m]
}
signed main(){
    m=read();scanf("%s%s",s+1,t+1);init();
    for (int i=1;i<=len2;i++) dp(i);
    for (int i=0;i<=m;i++) res+=ans[i];
    printf("%lld\n",res);return _4781;
}
```
