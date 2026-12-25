非常好的 ODT 的练手题。
## 思路
可以维护每台机器最后一次运行的时间，每一次制造部件可以视为将 $\lbrack l_i,r_i\rbrack$ 范围内机器的最后运行时间修改为一个公差为 1 的等差数列，这就相当于一个区间覆盖操作，于是我们就可以使用 ODT 来维护，每一个三元组 $(l,r,v)$ 表示区间 $\lbrack l,r\rbrack$ 的值为一个首项为 $v$ 公差为 1 的等差数列。\
接下来考虑如何统计答案。可以在每次覆盖操作时暴力枚举被覆盖的区间，用一个 vector 记录被覆盖区间与新区间的差和被覆盖区间的长度。在完成所有操作后把所有询问离线下来，按从大到小排序。对于一个被覆盖区间，如果它能对一个询问做出贡献，那它也可以对小于这个询问的所有询问做出贡献，于是我们将 vector 里存储的结果也按照记录的值从小到大排序，然后从后往前扫统计每个询问的答案，最后将询问的顺序还原，直接输出即可。
## AC 代码
这里因为 `set` 的迭代器实在是难以使用，于是手写了一遍平衡树。
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 400000
#define Inf (1ll*N*INT_MAX)
using namespace std;
struct Interval{
    int l,r,v;
    bool friend operator<(Interval const x,Interval const y){return x.l<y.l;}
    bool friend operator>(Interval const x,Interval const y){return x.l>y.l;}
    bool friend operator<=(Interval const x,Interval const y){return x.l<=y.l;}
    bool friend operator>=(Interval const x,Interval const y){return x.l>=y.l;}
    Interval friend operator-(Interval const x,int const y){return {x.l-y,x.r,x.v};}
};//这里定义的是 ODT 维护的区间，重载运算符方便平衡树维护
struct Node{int s[2],size,rnd;Interval v;};
struct Problem{int x,id,ans;};
struct Ans{int v,len;};
int n,m,q,ul,ur,sum=1;
Problem p[N+5];
vector<Ans>ans;
struct FHQ{//平衡树
    int root=0,tot=0,usum;
    Node tree[N+5];
    mt19937 rnd;
    vector<int>mem;
    int ask(){
        if(mem.empty())return ++tot;
        int u=mem.back();
        mem.pop_back();
        return u;
    }
    void remove(int x){mem.push_back(x);return;}
    void init(){
        srand(time(0));
        rnd.seed(rand()^time(0));
        return;
    }
    void pushup(int x){tree[x].size=tree[tree[x].s[0]].size+1+tree[tree[x].s[1]].size;return;}
    int newNode(Interval v){
        int p=ask();
        tree[p].s[0]=tree[p].s[1]=0;
        tree[p].size=1,tree[p].v=v,tree[p].rnd=rnd();
        return p;
    }
    void treeRemove(int x){//再删除节点的同时统计答案
        if(!x)return;
        treeRemove(tree[x].s[0]);
        ans.push_back({usum-tree[x].v.v-1,tree[x].v.r-tree[x].v.l+1});
        usum+=tree[x].v.r-tree[x].v.l+1;
        remove(x);
        treeRemove(tree[x].s[1]);
        return;
    }
    void split(int now,Interval k,int &x,int &y){
        if(!now){x=y=0;return;}
        if(tree[now].v<=k)x=now,split(tree[now].s[1],k,tree[x].s[1],y);
        else y=now,split(tree[now].s[0],k,x,tree[y].s[0]);
        pushup(now);
        return;
    }
    int merge(int u,int v){
        if(!u||!v)return u|v;
        if(tree[u].rnd<tree[v].rnd){
            tree[u].s[1]=merge(tree[u].s[1],v);
            pushup(u);
            return u;
        }
        else{
            tree[v].s[0]=merge(u,tree[v].s[0]);
            pushup(v);
            return v;
        }
        return 0;
    }
    int insert(Interval v){
        int x,y,p;
        split(root,v,x,y);
        p=newNode(v);
        root=merge(merge(x,p),y);
        return p;
    }
    void delet(Interval l,Interval r,bool f){
        int x,y,z;
        split(root,r,x,z);
        split(x,l-1,x,y);
        if(f)treeRemove(y);
        else remove(y);
        root=merge(x,z);
        return;
    }
    int kth(int x,int k){
        while(x){
            if(k<tree[tree[x].s[0]].size+1)x=tree[x].s[0];
            else if(k==tree[tree[x].s[0]].size+1)break;
            else k-=tree[tree[x].s[0]].size+1,x=tree[x].s[1];
        }
        return x;
    }
    int find(Interval v){
        int x,y,k;
        split(root,v,x,y);
        k=kth(x,tree[x].size);
        root=merge(x,y);
        return k;
    }
}tree;
int split(int p){//分裂操作
    int t=tree.find({p,0,0});
    if(tree.tree[t].v.l==p)return t;
    int l=tree.tree[t].v.l,r=tree.tree[t].v.r,v=tree.tree[t].v.v;
    tree.delet(tree.tree[t].v,tree.tree[t].v,0);
    tree.insert({l,p-1,v});
    return tree.insert({p,r,v+p-l});//注意分裂后的右区间的首项与原区间不同
}
void assign(int l,int r,int v){
    int il=split(l),ir=split(r+1);
    tree.usum=v;
    tree.delet(tree.tree[il].v,tree.tree[ir].v-1,1);//在删除的同时统计答案
    tree.insert({l,r,v});
    return;
}
bool cmp1(Problem x,Problem y){return x.x>y.x;}
bool cmp2(Problem x,Problem y){return x.id<y.id;}
bool cmp3(Ans x,Ans y){return x.v<y.v;}
int read(){
    int f=1,g=0;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while('0'<=ch&&ch<='9'){
        g=g*10+ch-'0';
        ch=getchar();
    }
    return f*g;
}
void print(int x){
    if(x<0){
        putchar('-');
        x*=-1;
    }
    if(x>9)print(x/10);
    putchar(x%10+'0');
    return;
}
main(){
    tree.init();
    n=read(),m=read(),q=read();
    tree.insert({1,n+1,Inf});//给区间赋初值，注意初值要足够大
    for(int i=1;i<=m;i++){
        ul=read(),ur=read();
        assign(ul,ur,sum);
        sum+=ur-ul+1;
    }
    for(int i=1;i<=q;i++)p[i].x=read(),p[i].id=i;
    sort(p+1,p+1+q,cmp1);//将询问排序
    sort(ans.begin(),ans.end(),cmp3);//将统计的答案排序
    sum=0;
    for(int i=1;i<=q;i++){
        while(ans.size()&&ans.back().v>=p[i].x){
            sum+=ans.back().len;
            ans.pop_back();
        }
        p[i].ans=sum;//统计答案
    }
    sort(p+1,p+1+q,cmp2);//还原
    for(int i=1;i<=q;i++)print(p[i].ans),putchar(' ');
    return 0;
}
```
