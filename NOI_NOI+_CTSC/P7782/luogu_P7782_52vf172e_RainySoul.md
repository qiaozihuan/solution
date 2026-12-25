萌新初学淀粉质，来写一个题解。

这种树上路径计数问题一看就是点分治丫。我们每次取出一个重心 $x$ 进行分治，把树上路径分成经过 $x$ 的与不经过 $x$ 的。本次只处理经过 $x$ 的路径，剩下的递归子树处理就可以了。

接下来讲讲如何算经过 $x$ 的答案。对于重心 $x$ 我们一个一个子树地处理，使用树状数组维护深度相关的信息，一边 $\text{dfs}$ 一边计算答案。具体来说，当前点 $u$ 到 $x$ 的距离为 $dis$，就在树状数组里面查询深度在 $[L-dis,R-dis]$ 内的其他子树的点有多少个，这些点都能与 $u$ 拼成一条长度在 $[L,R]$，以 $u$ 为端点的路径。处理完一个子树之后就把这个子树内的深度信息加入到树状数组里面。

注意到对于同一个重心来说，经过子节点的路径也必然经过父节点，因此父节点要继承子节点的答案。

还没有做完，聪明的小朋友会发现一个问题，因为我们是边 $\text{dfs}$ 边统计答案的，这导致如果先经过子树 $a$ 再经过子树 $b$ 的话，两个端点在 $a$ 和 $b$ 中的路径只在 $b$ 计算了答案，而在 $a$ 把答案漏了。这咋办？好办，正着扫一遍，反着扫一遍就行了，注意反着扫的时候对重心的答案没有贡献。

时间复杂度 $O(n \log^2 n)$，虽然标算是 $O(n \log n)$ 的但是这个做法常数不大，也是能过的。

然后你哐哐写完代码之后交上去发现 $\text{T}$ 了，再一想发现每次清空树状数组非常耗时间，这里可以使用一个叫做“时间戳” 的东西，即对树状数组上每个位置打时间标记，如果这个位置的修改操作是早于当前时间的那么不用管它，直接当成 $0$。这样就无需清空了。

AC code：

```
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=1000010;
int n,L,R,rt,sum,flag;
int sz[N],son[N],fa[N],vis[N],dis[N],ans[N];
vector<int> e[N],distan;
struct BIT{
	int f[N],tim,c[N];
	int lowbit(int x){return x&(-x);}
	int get(int x){
        if(f[x]==tim)return c[x];
        return 0;
    }
	void add(int pos){
        for(int i=pos;i<=R;i+=lowbit(i)){
            c[i]=get(i)+1;
            f[i]=tim;
        }
    }
	int sum(int pos){
        int res=0;
        while(pos>0){
            res+=get(pos);
            pos-=lowbit(pos);
        }
        return res;
    }
	int query(int l,int r){return sum(r)-sum(l-1);}
}t;
void getrt(int now,int fz){
    sz[now]=1,son[now]=0;
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i];
        if(to==fz||vis[to])continue;
        getrt(to,now);
        sz[now]+=sz[to];
        if(sz[to]>son[now])son[now]=sz[to];
    }
    son[now]=max(son[now],sum-sz[now]);
    if(son[now]<son[rt])rt=now;
}
int getdis(int now,int fz){
    distan.push_back(dis[now]);//记录当前子树的深度信息
    int res=0;
    if(R-dis[now]>=1)res+=t.query(max(1ll,L-dis[now]),R-dis[now]);//边dfs就直接算了
    if(dis[now]>=L&&dis[now]<=R&&flag==1)res++;//单独处理一下 (重心--now) 的这样的路径
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i];
        if(to==fz||vis[to])continue;
        dis[to]=dis[now]+1;
        res+=getdis(to,now);//继承子节点的答案
    }
    ans[now]+=res;
    return res;
}
void calc(int now){
    flag=1;
    t.tim++;//时间戳
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i];
        if(vis[to])continue;
        dis[to]=1,distan.clear();
        ans[now]+=getdis(to,now);
        for(int j=0;j<(int)distan.size();j++)t.add(distan[j]);//将当前子树的深度信息加入树状数组
    }
    flag=0;
    t.tim++;
    for(int i=(int)e[now].size()-1;i>=0;i--){//倒着扫
        int to=e[now][i];
        if(vis[to])continue;
        dis[to]=1,distan.clear();
        getdis(to,now);//注意此处对ans[now]没有贡献了
        for(int j=0;j<(int)distan.size();j++)t.add(distan[j]);
    }
}
void solve(int now){
    vis[now]=1;
    calc(now);//处理经过now的路径
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i];
        if(vis[to])continue;
        rt=0,son[rt]=sum=sz[to];
        getrt(to,now);
        solve(rt);//递归子树
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>L>>R;
    for(int i=2;i<=n;i++){
        cin>>fa[i];
        e[fa[i]].push_back(i);
        e[i].push_back(fa[i]);
    }
    son[rt]=n,sum=n;
    getrt(1,0);//找重心
    solve(rt);//点分治
    for(int i=1;i<=n;i++)cout<<ans[i]<<'\n';
    return 0;
}
```
