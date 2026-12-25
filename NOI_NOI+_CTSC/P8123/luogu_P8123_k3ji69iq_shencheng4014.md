# P8123 [BalticOI 2021] Inside information (Day1)

## 思路：

本题的操作总结一下就是，合并，查询存在/个数，大概可以联想到线段树合并，平衡树，set 的启发式合并之类的。但是这里的在线查询建立在合并的基础之上，而且合并不是那种连通块的那种完全合并，所以说 set、平衡树就不应该考虑了。

那么就可以顺着线段树合并的大框架往下走，首先肯定要先思考如何处理第一个操作。手模几遍之后就可以发现这个合并似乎并没有方向性，也就是说如果 $a,b$ 要合并，是不能直接把 $a$ 的信息合并到 $b$ 上面的，因为之后可能会让 $a$ 与其他节点继续合并，但是这样操作会让后续操作影响 $b$ 的信息。那么因此就要思考是不是可以新开一个结点来直接存储 $a,b$ 的值，就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/tjtrfy36.png)


到这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/7pvtrc6m.png)

那么这张图里面 $3$ 号结点就存储了 $1,2$ 号节点的信息。然后就是思考如果对于 $1$ 号点后续还有合并操作，应该如何做。这里 $3$ 号结点存储了 $1$ 号节点合并了之后的值，也就是说如果后面又来了一个结点和 $1$ 合并，就相当于那个节点和 $3$ 合并（仿照 $1,2$ 号点合并的方式），这样这个操作就不会影响二号点的信息。为了方便起见，称 $3$ 号点这种虚拟的点叫做合并点，结点 $i$ 当前所指向的的合并点就是 $to_i$ 。

那么对于 $i,j$ 两个点的合并操作，就可以直接合并 $to_i,to_j$ 然后对于这两个点合并所产生的新的结点 $p$,则让 $to_i,to_j$ 都指向 $p$。代码是这样：

~~~c++
void solve_merge(int u,int v){
	int tu=to[u];
	int tv=to[v];
	int np=++tot2;//新的合并点
	cntfa[tu]++;
	cntfa[tv]++;
	merge(rt[np],rt[tu],rt[tv],1,n);//线段树合并
	to[u]=np;
	to[v]=np;
}
~~~

 

图示：

![](https://cdn.luogu.com.cn/upload/image_hosting/sypsmhdn.png)

现在 $4$ 要和 $2$ 合并，此时 $to_4=4,to_2=3$ 那么就让 $3,4$ 合并，再让 $2,4$ 的 $to$ 指针指向 $5$。

![](https://cdn.luogu.com.cn/upload/image_hosting/0kjlddq7.png)

那么对于操作二，就可以直接在 $to_a$ 这棵线段树上面直接去查询，复杂度 $O(\log_2n)$。

现在问题就在于操作三。我们先考虑怎么转化这个问题，存储数据块 $a$ 的数量，也就是线段树里面包含了 $a$ 的结点数，也就是与 $a$ 的合并点被合并过的总次数，放在图上面，就是合并点里面 $a$ 的“祖先”结点的个数。

如上图，若此时要查询存储数据块 $1$ 的数量，就是这几个点：

![](https://cdn.luogu.com.cn/upload/image_hosting/67dxez10.png)

这个类似于树的图上面肯定是会不断加点，在线处理复杂度肯定爆炸。所以说可以考虑在线处理操作 $1,2$ 然后在最后的图上单独处理操作 $3$。

下图是样例建图完成之后的图：

![](https://cdn.luogu.com.cn/upload/image_hosting/cpa2p5p6.png)

那么对于 $1,2$ 而言他们的“祖先”有 $7,8,9,10,11$ 那么答案就是 $5+1=6$ 这里的 $+1$ 是指他们结点自己。

因此在离线之后这玩意也很好写，直接从 $11,10$ 跑 dfs（有方向地，自上而下） ，存储路径上的链，对于每一个实际节点直接处理答案，如果发现一个节点有多个父亲，就暂时停下，等到其所有父亲全部被遍历之后再继续走下去。

又可以发现这玩意是最后的图，也就是说可能会多算结点（把一个询问之后才加入的结点也算进去了）。那么就可以直接对于每一个询问记录一个当时合并点编号的最大值，然后处理询问时二分查找就可以了。为了维护这个，再对于虚拟结点跑一次线段树合并，时空复杂度都是 $O(n \log_2 n)$ 可以接受。

## code:

~~~c++
#include <bits/stdc++.h>
#define lowbit(x) (x&(-x))  // 计算二进制中最低位的1对应的值
using namespace std;
const int N=5e5;  // 最大节点数

// 数据结构定义
int to[N];        // 节点当前所属的合并点（连通块代表）
int rt[N];        // 每个节点对应的线段树根节点
int cntfa[N];     // 记录节点的父节点数量（用于拓扑排序）
int n,q;          // n: 初始节点数, q: 操作数

// 线段树节点
struct node{
    int ls,rs;    // 左右子节点
    int cnt;      // 子树中元素数量
}tr[N<<8];        // 动态开点线段树节点池

int tot1=0;       // 线段树节点计数器
int tot2;         // 总节点计数器（包括初始节点和合并点）

vector <int> g[N];  // 树结构，存储合并关系

// 线段树单点更新
void update(int &p,int l,int r,int pos,int val){
    if(!p) p=++tot1;  // 动态创建新节点
    tr[p].cnt+=val;   // 更新节点计数
    
    if(l==r) return;  // 到达叶子节点
    
    int mid=(l+r)>>1;
    if(pos<=mid) update(tr[p].ls,l,mid,pos,val);
    else update(tr[p].rs,mid+1,r,pos,val);
}

// 合并两棵线段树
void merge(int &p,int x,int y,int l,int r){
    if(!x || !y){  // 其中一个为空，直接返回另一个
        p=(x|y);
        return;
    }
    
    p=++tot1;  // 创建新节点
    tr[p].cnt=tr[x].cnt+tr[y].cnt;  // 合并计数
    
    if(l==r) return;  // 叶子节点直接返回
    
    int mid=(l+r)>>1;
    // 递归合并左右子树
    merge(tr[p].ls,tr[x].ls,tr[y].ls,l,mid);
    merge(tr[p].rs,tr[x].rs,tr[y].rs,mid+1,r);
}

// 查询线段树中是否存在某个点
int query(int p,int l,int r,int pos){
    if(!p) return 0;  // 空树返回0
    
    if(l==r){  // 到达叶子节点
        if(tr[p].cnt) return 1;  // 存在返回1
        return 0;
    }
    
    int mid=(l+r)>>1;
    if(pos<=mid) return query(tr[p].ls,l,mid,pos);
    else return query(tr[p].rs,mid+1,r,pos); 
}

// 查询线段树区间计数
int query_cnt(int p,int l,int r,int ql,int qr){
    if(ql>qr) return 0;  // 无效区间
    
    if(ql<=l && r<=qr) return tr[p].cnt;  // 完全包含
    
    int mid=(l+r)>>1;
    if(ql>mid) return query_cnt(tr[p].rs,mid+1,r,ql,qr);
    if(qr<=mid) return query_cnt(tr[p].ls,l,mid,ql,qr);
    return query_cnt(tr[p].ls,l,mid,ql,qr)+query_cnt(tr[p].rs,mid+1,r,ql,qr);
}

// 合并两个节点所属的连通块
void solve_merge(int u,int v){
    int tu=to[u];  // u当前所属的合并点
    int tv=to[v];  // v当前所属的合并点
    int np=++tot2; // 创建新的合并点
    
    // 构建树结构
    g[np].push_back(tu);
    g[np].push_back(tv);
    
    // 更新父节点计数
    cntfa[tu]++;
    cntfa[tv]++;
    
    // 合并线段树
    merge(rt[np],rt[tu],rt[tv],1,n);
    
    // 更新节点所属合并点
    to[u]=np;
    to[v]=np;
}

// 查询操作：检查节点x是否在y的连通块中
int solve_query(int x,int y){
    // 查询y所属合并点的线段树中是否存在x
    int flag=query(rt[to[x]],1,n,y);
    return flag-2;  // 返回特定值（-1或-2）
}

// 存储查询结果
int ans[N],tot_ans=0;  // 答案数组和计数器

// 查询结构体
struct qst{
    int id;    // 查询ID
    int lim;   // 查询限制条件
};

vector <qst> que[N];  // 每个节点的查询列表
vector <int> st;      // 拓扑排序起点（入度为0的节点）
int rt2[N];           // 辅助线段树根节点（用于计数查询）

// DFS遍历合并树处理计数查询
void dfs(int u,int fa){
    if(u>n){  // 合并点（非初始节点）
        int cur=0;
        if(fa){
            // 合并当前节点和父节点的线段树
            merge(cur,rt2[u],rt2[fa],1,tot2);
            rt2[u]=cur;
        } 
        
        // 减少父节点计数，当计数为0时继续DFS
        if(cntfa[u]>1) cntfa[u]--;
        else for(int v:g[u]) dfs(v,u);
    }
    else{  // 初始节点
        // 处理该节点上的所有查询
        for(qst q:que[u]){
            // 查询满足条件的合并点数量
            ans[q.id]=query_cnt(rt2[fa],1,tot2,n+1,q.lim);
        }
    }
}

// 处理计数查询
void solve_count(){
    // 初始化辅助线段树：为每个合并点添加标记
    for(int i=n+1;i<=tot2;i++) 
        update(rt2[i],1,tot2,i,1);
    
    // 找到所有入度为0的节点作为DFS起点
    for(int i=1;i<=tot2;i++) 
        if(cntfa[i]==0) st.push_back(i);
    
    // 从每个起点开始DFS
    for(int u:st){
        dfs(u,0);
    } 
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>q;
    tot2=n;  // 初始节点数为n
    
    // 初始化
    for(int i=1;i<=n;i++){
        to[i]=i;            // 初始时每个节点独立
        update(rt[i],1,n,i,1);  // 在线段树中添加节点
    }
    
    q+=(n-1);  // 总操作数包括初始的n-1次合并
    
    // 处理所有操作
    for(int i=1;i<=q;i++){
        char opt;
        int a,b;
        cin>>opt;
        
        if(opt=='S'){  // 合并操作
            cin>>a>>b;
            solve_merge(a,b);
        }
        else if(opt=='Q'){  // 连通性查询
            cin>>a>>b;
            ans[++tot_ans]=solve_query(a,b);
        }
        else if(opt=='C'){  // 计数查询
            cin>>a;
            que[a].push_back({++tot_ans,tot2});
        }
    } 
    
    // 处理计数查询
    solve_count();
    
    // 输出结果
    for(int i=1;i<=tot_ans;i++){
        if(ans[i]==-1) cout<<"yes\n";    // 连通
        else if(ans[i]==-2) cout<<"no\n"; // 不连通
        else cout<<ans[i]+1<<'\n';       // 计数结果
    }
    
    return 0;
}
~~~
