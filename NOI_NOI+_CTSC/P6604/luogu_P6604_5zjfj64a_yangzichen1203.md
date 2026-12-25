容易想到猫树，但存在更优做法。

# 猫树

把询问挂到猫树节点上处理，分成左侧，右侧，跨侧 $3$ 种类型。

对于单侧的，可以单调栈处理，左边单调递减，右边单调递增。

对于跨侧的，左边只用考虑单调递增，右边只用考虑单调递减，我们通过归并左右来得知每个节点对侧第一个比它小的节点的位置。查询时分讨一下是否另一侧取完，二分找到界点即可。

时间复杂度 $O(n\log n+q\log n)$。

# 笛卡尔树

对于每个区间 $[l,r]$ 找到最小值位置 $m$，则分成左侧，右侧，跨侧 $3$ 种类型。

跨侧答案就是 $a_m(m-l)(r-m)$，直接 $O(1)$ 算即可。

不妨记 $f([l_1,r_1],[l_2,r_2])$ 表示左端点在 $[l_1,r_1]$，右端点在 $[l_2,r_2]$ 的答案。

$$f([l,m-1],[l,m-1])$$

$$=f([l,n],[l,n])-f([m,n],[m,n])-f([l,m-1],[m,n])$$

先考虑 $f([i,n],[i,n])$ 部分。

$$f([i,n],[i,n])=f([i+1,n],[i+1,n])+f([i,i],[i,n])$$

设 $f([i,i],[i,n])=F_i$，发现 $F_i=F_{nxt_i}+a_i(nxt_i-i)$，用单调栈求出 $nxt_i$，即可 $O(n)$ 预处理。

对于 $f([l,m-1],[m,n])$，由于它一定过 $m$，所以最小值一定在右侧，就等于 $(m-l)F_m$。

另一侧同理。

时间复杂度瓶颈在于求最小值位置，$O(n\log n)-O(1)$ 或 $O(n)-O(1)$ 做 RMQ 即可。

时间复杂度 $O(n\log n+q)$ 或 $O(n+q)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 100005
#define MAXM 17
#define inf (1<<30)
int n,q,op;
namespace gen{
	typedef unsigned long long ull;
	ull s,a,b,c,lastans=0;
    void init(){
        cin>>s>>a>>b>>c;
    }
	ull rand(){
		return s^=(a+b*lastans)%c;
	}
};
int a[MAXN],lg[MAXN],st[MAXM][MAXN];
inline int get(int x,int y){
    return a[x]<a[y]?x:y;
}
unsigned long long F[MAXN],G[MAXN],f[MAXN],g[MAXN];
void init(){
    For(i,2,n){
        lg[i]=lg[i>>1]+1;
    }
    For(i,1,n){
        st[0][i]=i;
    }
    For(i,1,lg[n]){
        For(j,1,n-(1<<i)+1){
            st[i][j]=get(st[i-1][j],st[i-1][j+(1<<(i-1))]);
        }
    }
    stack<int> s;
    s.push(n+1);
    a[n+1]=-inf;
    dFor(i,n,1){
        while(a[i]<=a[s.top()]) s.pop();
        int p=s.top();
        F[i]=F[p]+1ull*a[i]*(p-i);
        f[i]=f[i+1]+F[i];
        s.push(i);
    }
    while(!s.empty()) s.pop();
    s.push(0);
    a[0]=-inf;
    For(i,1,n){
        while(a[i]<=a[s.top()]) s.pop();
        int p=s.top();
        G[i]=G[p]+1ull*a[i]*(i-p);
        g[i]=g[i-1]+G[i];
        s.push(i);
    }
}
inline int find(int l,int r){
    int k=lg[r-l+1];
    return get(st[k][l],st[k][r-(1<<k)+1]);
}
inline unsigned long long query(int l,int r){
    int m=find(l,r);
    unsigned long long ans=1ull*a[m]*(m-l+1)*(r-m+1);
    ans+=f[l]-f[m]-1ull*(m-l)*F[m];
    ans+=g[r]-g[m]-1ull*(r-m)*G[m];
    return ans;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>q>>op;
    For(i,1,n){
        cin>>a[i];
    }
    init();
    if(op){
        gen::init();
    }
    unsigned long long ans=0;
    For(i,1,q){
        int l,r;
        if(op==0){
            cin>>l>>r;
        }else{
            l=gen::rand()%n+1;
            r=gen::rand()%n+1;
            if(l>r) swap(l,r);
        }
        unsigned long long now=query(l,r);
        ans^=now;
        if(op) gen::lastans=now;
    }
    cout<<ans<<endl;
    return 0;
}
```

:::
