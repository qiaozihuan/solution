单次 check 是 $O(|s|)$，所以不能暴力 dp。

考虑按长度排序，先 check 所有的相邻两个串，找出不合法的位置，那么它们两个必然不在同一组。

若相邻两个 $(a,b),(b,c)$ 都不合法，则若有解 $(a,c)$ 必合法，可以先取这种方案最后判一遍。

考虑相邻不合法的位置 $(p,p+1),(i,i+1)$，有 $p+1\rightarrow i$ 均合法。

发现对于 $p,p+1,i,i+1$ 之间的匹配，可以调整变为 $p\rightarrow x+1,x\rightarrow i+1$ 均合法。

考虑两边都二分一下，~~多了一个 log。~~**其实直接二分没有多 log，下面的内容感兴趣可以阅读。**

可以二分 $x\rightarrow i+1$ 然后判断是否可行，那么先建子序列自动机复杂度就对了。

于是做到 $O(n|s|)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
constexpr int N=4005;
int n,m[N];char a[N][N];
int id[N];inline bool cmp(int x,int y){return m[x]<m[y];}
inline bool check(int x,int y){
    if(!x)return 1;
    for(int i=1,j=1;i<=m[x];i++){
        while(j<=m[y]&&a[x][i]!=a[y][j])j++;
        if(j>m[y])return 0;j++;
    }
    return 1;
}
inline int cdc(char x){
    if(x=='A')return 0;
    if(x=='C')return 1;
    return 2;
}
int k,nxt[N][3];
inline void bld(int x){
    k=m[x];rep(_,0,2)nxt[k][_]=-1;
    per(i,k-1,0){
        rep(_,0,2)nxt[i][_]=nxt[i+1][_];
        nxt[i][cdc(a[x][i+1])]=i+1;
    }
}
inline bool CHECK(int x){
    if(!x)return 1;
    int p=0;rep(i,1,m[x]){
        p=nxt[p][cdc(a[x][i])];
        if(p==-1)return 0;
    }
    return 1;
}
int nx[N];bool vis[N];
int main(){
    scanf("%d",&n);rep(i,0,n)scanf("%s",a[i]+1),m[i]=strlen(a[i]+1);
    rep(i,1,n)if(!check(i,0))return printf("impossible\n"),0;
    rep(i,1,n)id[i]=i;sort(id+1,id+n+1,cmp);
    int p=0;rep(i,1,n-1)if(!check(id[i],id[i+1])){
        if(p+1==i||check(id[p],id[i+1])){
            rep(j,p+1,i-1)nx[j]=j+1;
            nx[p]=i+1;
        }
        else if(check(id[p],id[i])&&check(id[p+1],id[i+1])){
            bld(id[i+1]);int pl=p+1;
            for(int l=p+1,r=i-1,mid;mid=l+r>>1,l<=r;)
            if(CHECK(id[mid]))pl=mid,l=mid+1;else r=mid-1;
            int pr=min(i,pl+1);if(p+2<=pr&&check(id[p],id[pr])){
                int x=pr-1;
                rep(j,p+1,x-1)nx[j]=j+1;
                nx[x]=i+1,nx[p]=x+1;
                rep(j,x+1,i-1)nx[j]=j+1;
            }
            else return printf("impossible\n"),0;
        }
        else return printf("impossible\n"),0;
        p=i;
    }
    rep(j,p+1,n-1)nx[j]=j+1;rep(i,1,n)if(!check(id[i],id[nx[i]]))return printf("impossible\n"),0;
    for(int i=1;i;i=nx[i])vis[i]=1;int cnt[2]={0,0};rep(i,1,n)cnt[vis[i]]++;
    printf("%d %d\n",cnt[0],cnt[1]);rep(_,0,1){
        int s=1;while(s<=n&&vis[s]!=_)s++;if(s==n+1)continue;
        for(;s;s=nx[s]){rep(i,1,m[id[s]])printf("%c",a[id[s]][i]);putchar('\n');}
    }
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static evolve.cpp -o %;size %;time ./%
g++ -O2 -std=c++14 -static chk.cpp -o %;./% evolve.in evolve.out evolve.ans
*/
```
