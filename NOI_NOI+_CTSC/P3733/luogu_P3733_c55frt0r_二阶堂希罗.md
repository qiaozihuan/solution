首先，我们简化一下题意：

>初始我们给定一个边带权的无向图。
>
>之后有 $Q$ 次操作，每次操作是：
>
> 1. 加入一条边。
>
> 2. 删除**在操作中加入**的一条边。
>
> 3. 修改**在操作中加入**的一条边的边权。
>
>你需要维护每次操作后，经过根节点 $1$ 的环（可以是非简单环）中最大的异或和。

我们考虑答案的形式，即**经过根节点 $1$ 的环中最大的异或和**，其拥有什么性质。

这里先抛出结论：建出 dfs 树之后，**经过根节点 $1$ 的环中最大的异或和，可以由若干个只包含一条非树边的环异或得来**。

那么我们的加边操作相当于新增一个环，删边操作相当于删除一个环，改边权可以理解为先删再加。由于我们只需要关心环的异或值，**每个环可以独立考虑，视为一个数字**。

于是我们将问题转化为了：**初始有若干个数，之后执行加数和删数操作，求每次操作之后，所有数任选异或得到的最大的异或和**。

既然每次操作只会在时间轴上的一个区间产生贡献，那么我们考虑**线段树分治**。即**对时间轴建一棵线段树**，每个加入操作产生的贡献**只修改其存在的时间段**。

建好了线段树，考虑维护什么，若干个数任选产生的最大异或和，显然**维护线性基**。

于是我们对时间轴建线段树，维护一段时间轴区间被贡献的线性基。最后遍历一遍线段树，求出每个叶子节点（即一个时刻）的线性基，用这个线性基求出答案。

接下来分析时间复杂度。每次区间操作影响 $\log Q$ 个区间，每次插入线性基的操作为 $\frac{len^2}{w}$，所以所有区间修改的复杂度为 $\frac{Q\log Q len^2}{w}$，合并的时间复杂度在实际跑的时候比较玄学，不是很好分析。

::::info[代码实现]
```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
#include<bitset>
#define int long long
#define PIB pair<int,bitset<1005> >
using namespace std;
int n,m,Q,vis[1005],a[1005],b[1005];
PIB lst[1005];
bitset<1005> len[1005],ans[1005];
vector<PIB>s[1005];
struct node{
    bitset<1005>p[1005];
}tr[4005];
void insert(bitset<1005>*x,bitset<1005>y){//往线性基插入一个数
    for(int i=1000;i>=0;i--){
        if(y[i]==0) continue;
        if(x[i]==0){
            x[i]=y;
            return;
        }else y^=x[i];
    }
}
void merge(bitset<1005>*x,bitset<1005>*y){//合并线性基
    for(int i=1000;i>=0;i--) if(y[i]!=0) insert(x,y[i]);
}
bitset<1005>getmx(bitset<1005>*x){//求出一个线性基的最大异或和
    bitset<1005>res;
    for(int i=1000;i>=0;i--){
        if(x[i]==0) continue;
        if(res[i]==0) res^=x[i];
    }
    return res;
}
void dfs1(int x,int fa){//求出dfs树
    vis[x]=1;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i].first;
        bitset<1005>w=s[x][i].second;
        if(vis[y]) insert(tr[1].p,len[x]^len[y]^w);
        //len[x]^len[y]^w为包含非树边w的环
        else{
            len[y]=len[x]^w;
            dfs1(y,x);
        }
    }
}
void update(int k,int l,int r,int x,int y,bitset<1005>v){//在时间轴区间[x,y]插入线性基v
    if(r<x||l>y) return;
    if(x<=l&&r<=y){
        insert(tr[k].p,v);
        return;
    }
    int mid=(l+r)/2;
    update(k*2,l,mid,x,y,v);update(k*2+1,mid+1,r,x,y,v);
}
void getans(int k,int l,int r){//遍历线段树
    if(l>r) return;//注意：本题Q可能为0，不特判可能RE
    if(l==r){
        ans[l]=getmx(tr[k].p);
        return;
    }
    int mid=(l+r)/2;
    merge(tr[k*2].p,tr[k].p);
    merge(tr[k*2+1].p,tr[k].p);//合并线性基
    getans(k*2,l,mid);getans(k*2+1,mid+1,r);
}
signed main(){
    cin>>n>>m>>Q;
    for(int i=1;i<=m;i++){
        int x,y;bitset<1005>z;
        cin>>x>>y>>z;
        s[x].push_back({y,z});
        s[y].push_back({x,z});
    }
    dfs1(1,0);
    int tot=0;
    for(int i=1;i<=1;i++){//输出bitset，实现较繁琐，可封装函数
        bool flag=0;
        bitset<1005>ans=getmx(tr[1].p);
        for(int j=1000;j>=0;j--){
            if(ans[j]==1) flag=1;
            if(flag) cout<<ans[j];
        }
        if(!flag) cout<<0;
        cout<<endl;
    }
    for(int i=1;i<=Q;i++){
        string op;cin>>op;int x,y;bitset<1005>z;
        if(op=="Add"){
            tot++;
            cin>>x>>y>>z;
            a[tot]=x,b[tot]=y;
            lst[tot]={i,z^len[a[tot]]^len[b[tot]]};
            //记录编号为tot的高铁信息
        }else if(op=="Cancel"){
            cin>>x;
            update(1,1,Q,lst[x].first,i-1,lst[x].second);
            //删除时插入贡献
            lst[x]={0,0};
        }else{
            cin>>x>>z;
            update(1,1,Q,lst[x].first,i-1,lst[x].second);
            lst[x]={i,z^len[a[x]]^len[b[x]]};
            //修改权值可以看为删除+加入
        }
    }
    for(int i=1;i<=Q;i++){
        if(lst[i].first!=0){
            update(1,1,Q,lst[i].first,Q,lst[i].second);
        }
    }
    getans(1,1,Q);
    for(int i=1;i<=Q;i++){
        bool flag=0;
        for(int j=1000;j>=0;j--){
            if(ans[i][j]==1) flag=1;
            if(flag) cout<<ans[i][j];
        }
        if(!flag) cout<<0;
        cout<<endl;
    }
    return 0;
}
```

::::
