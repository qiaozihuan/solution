### 题意
选出一些点，要求每个子树选出的点数不超过子树大小一半，求最大点权和。
### 思路
考虑若儿子节点都满足了上述限制，再把这个节点放进去，如果超出了限制，就把最小的点权撇了，容易发现这样不会破坏儿子节点的合法性。用可并堆维护即可。（但本人太菜了，只会启发式合并。）
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+5;
int n,w[N],siz[N];
ll ans;
vector<int>a[N];
priority_queue<int,vector<int>,greater<int>>q[N];
#define getchar getchar_unlocked
#define putchar putchar_unlocked
int read(){
	char c=getchar(),lst=0;
    int x=0;
    while(c<48||c>57) lst=c,c=getchar();
    while(c>47&&c<58) x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return lst=='-'?-x:x;
}
void _write(ll x){
    if(x>9) _write(x/10);
    putchar(x%10+48);
}
void write(ll x,char c){
    if(x<0) putchar('-'),x=-x;
    _write(x),putchar(c);
}
void merge(int x,int y){
    if(q[x].size()<q[y].size()) swap(q[x],q[y]);
    while(!q[y].empty()) q[x].push(q[y].top()),q[y].pop();
}
void dfs(int x,int fa){
    siz[x]=1;
    for(int y:a[x])
        if(y!=fa) dfs(y,x),merge(x,y),siz[x]+=siz[y];
    q[x].push(w[x]);
    if(q[x].size()>siz[x]/2) q[x].pop();
}
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++) w[i]=read();
    for(int i=1;i<n;i++){
        int x,y;
        x=read(),y=read();
        a[x].push_back(y);
        a[y].push_back(x);
    }
    dfs(1,0);
    while(!q[1].empty()) ans+=q[1].top(),q[1].pop();
    write(ans,'\n');
    return 0;
}
```
