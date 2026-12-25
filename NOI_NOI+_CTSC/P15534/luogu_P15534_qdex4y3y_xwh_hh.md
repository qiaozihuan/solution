没看懂官方题解，写一发点分治题解。  
我们考虑选取重心 $G$，处理 $u\rightarrow G$ 的路径的影响。  
考虑 dfs，维护从当前结点到 $G$ 的过程中各种货物分别会变成什么，每次相当于在所有操作之前进行一次交换，容易实现，撤销也容易实现。  
那么我们考虑每一次将询问拆解为 $u\rightarrow\cdots\rightarrow G\rightarrow s\rightarrow\cdots\rightarrow v$，处理掉 $u$ 到 $G$ 的部分，将 $s$ 到 $v$ 的部分留到下一层点分治求解。  
一共递归 $O(\log n)$ 层，每层的找重心以及 dfs 时间复杂度 $O(n)$，每层处理询问 $O(q)$，总时间复杂度 $O((n+q)\log n)$。  
场上想到这里，我觉得 $10^6$ 的范围应该能 $2s$ 稳过，写完调完后经过 35min 卡常，以最慢点 $4.96s$ 的速度成功通过。我无语了。  
为什么常数那么大啊！  
::::success[场上代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace io
{
	char *p1,*p2,buf[100001];
	#define getchar() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
	template<typename T>
	inline typename __gnu_cxx::__enable_if<__is_integer<T>::__value,T>::__type read()
	{
		T sum=0;
		char ch;
		do ch=getchar();                               while(!isdigit(ch));
		do sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar(); while( isdigit(ch));
		return sum;
	}
	template<typename T>
	inline typename __gnu_cxx::__enable_if<__is_integer<T>::__value,void>::__type read(T& sum)
	{
		sum=0;
		char ch;
		do ch=getchar();                               while(!isdigit(ch));
		do sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar(); while( isdigit(ch));
	}
	#undef getchar
}

int n,q;
vector<int>g[1000005];
int sz[1000005];
bool ban[1000005];
int e[1000005],cnt;//当前点分治范围内的结点
int v[1000005],w[1000005];
int s[1000005];//结点i在当前点分治的哪个子树内
vector<int>d[1000005];//从i出发的询问编号
int x[1000005];//从当前位置出发到当前重心，i会变成什么
int a[1000005],b[1000005];
void dfs(int u,int f=0){
    sz[u]=1; e[++cnt]=u;
    for(auto v:g[u]){
        if(ban[v]||v==f) continue;
        dfs(v,u); sz[u]+=sz[v];
    }
}
void dfs1(int u,int f=0,int col=0){
    s[u]=col;
    for(auto v:g[u]){
        if(ban[v]||v==f) continue;
        dfs1(v,u,col?col:v);
    }
}
int findG(){
    int ans=-1;
    for(int i=1;i<=cnt;i++){
        if(sz[e[i]]>=(cnt>>1)&&(ans==-1||sz[e[i]]<sz[ans])) ans=e[i];
    }
    return ans;
}
vector<int>tmp;
void dfs2(int u,int rt,int f=0){
    swap(x[a[u]],x[b[u]]);
    tmp=vector<int>();
    for(auto k:d[u]){
        if(s[u]==s[v[k]]&&s[u]!=-1){
            tmp.push_back(k); continue;
        }
        if(u!=rt) d[rt].push_back(k);
        else tmp.push_back(k);
        w[k]=x[w[k]]; 
    }
    d[u]=tmp;
    for(auto k:g[u]){
        if(k==f||ban[k]){
            continue;
        }
        dfs2(k,rt,u);
    }
    swap(x[a[u]],x[b[u]]);
}
void solve(int rt){//处理u所在连通块
    cnt=0; dfs(rt); rt=findG(); dfs1(rt);
    s[rt]=-1;
    dfs2(rt,rt);
    for(auto h:d[rt]){
        if(v[h]==rt) continue;
        d[s[v[h]]].push_back(h);
    }
    d[rt]=vector<int>();
    ban[rt]=1;
    for(int i=0;i<g[rt].size();i++){
        if(!ban[g[rt][i]]) solve(g[rt][i]);
    }
}
void write(int u){
    if(u<10) putchar(u+48);
    else{
        write(u/10); putchar(u%10+48);
    }
}
int deg[1000005];
int bh1[1000005],bh2[1000005];
int islist;
int main(){
    io::read(n); io::read(q);
    for(int i=1;i<=n;i++) io::read(a[i]);
    for(int i=1;i<=n;i++) io::read(b[i]);
    for(int i=1;i<n;i++){
        int u=io::read<int>(),v=io::read<int>();
        g[u].push_back(v); g[v].push_back(u);
        // deg[u]++; deg[v]++;
    }
    // islist=1;
    // for(int i=1;i<=n;i++){
    //     if(deg[i]>=3) islist=0;
    //     if(deg[i]==1) bh1[1]=i;
    // }
    for(int i=1;i<=q;i++){
        int u;
        io::read(u); io::read(v[i]); io::read(w[i]);
        d[u].push_back(i);
    }
    for(int i=1;i<=n;i++) x[i]=i;
    solve(1);
    for(int i=1;i<=q;i++){
        write(w[i]);
        putchar(10);
    }
    return 0;
}
```
::::
