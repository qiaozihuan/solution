# [题目传送门](https://www.luogu.com.cn/problem/P3960)

---

# 思路：

很好的一道动态开点线段树题。

考虑一下，每次取走一个人会发生什么：

![](https://cdn.luogu.com.cn/upload/image_hosting/gvuqinn8.png)

$17$ 所在的行，右边的部分全都向左移动一个，第 $m$ 列，从 $17$ 所在的列开始全部向上一个。

发现每一行之间都是独立的（除了最后一列）。

这样我们就可以把这个矩阵分割成如下的几块：

![](https://cdn.luogu.com.cn/upload/image_hosting/noasldzx.png)

这些部分互相是独立的，可以分别用数据结构来维护。

我们再考虑一下这个数据结构内需要包含什么东西。

操作 $1$：查询 $(x,y)$ 的元素。

操作 $2$：向末尾插入元素。

因为我们肯定不能把所有元素都插入到这个数据结构内，所以我们考虑动态开点线段树。

不同于一般的动态开点，这里选择在查询/插入的过程中动态开点以取代低效的建树过程。

具体而言，在查询/插入的时候，直接动态开点，如果它尚无儿子就新建儿子节点。

注意判断，什么时候节点的 $sum$ 有值。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e6+10;
const int INF=0x3f3f3f3f;
int n,m,q,x,y,cnt;
struct node{
    int son[2],fa,sub,l,r;
}tr[N];
struct Splay{
    int root;
    void pushup(int x){
        if(!x){
            return;
        }
        tr[x].sub=tr[x].r-tr[x].l+1;
        if(tr[x].son[0]){
            tr[x].sub+=tr[tr[x].son[0]].sub;
        }
        if(tr[x].son[1]){
            tr[x].sub+=tr[tr[x].son[1]].sub;
        }
    }
    bool check(int x){
        return tr[tr[x].fa].son[1]==x;
    }
    void rorate(int x){
        int y=tr[x].fa,z=tr[y].fa;
        bool w=check(x);
        tr[y].son[w]=tr[x].son[w^1];
        tr[tr[y].son[w]].fa=y;
        tr[y].fa=x;
        tr[x].son[w^1]=y;
        tr[x].fa=z;
        if(z){
            tr[z].son[tr[z].son[1]==y]=x;
        }
        pushup(y);
        pushup(x);
    }
    void splay(int x,int goal){
        for(int f;(f=tr[x].fa)!=goal;rorate(x)){
            if(tr[f].fa!=goal){
                rorate(check(x)==check(f)?f:x);
            }
        }
        if(!goal){
            root=x;
        }
    }
    int new_node(int l,int r){
        cnt++;
        tr[cnt].sub=(tr[cnt].r=r)-(tr[cnt].l=l)+1;
        return cnt;
    }
    void init(int l,int r){
        root=new_node(l,r);
    }
    int next_node(int x){
        splay(x,0);
        int pos=tr[x].son[1];
        while(tr[pos].son[0]){
            pos=tr[pos].son[0];
        }
        return pos;
    }
    int last_node(int x){
        splay(x,0);
        int pos=tr[x].son[0];
        while(tr[pos].son[1]){
            pos=tr[pos].son[1];
        }
        return pos;
    }
    int split(int x,int k){ 
        if(k>=tr[x].r||k<tr[x].l){
            return x;
        }
        int y=new_node(k+1,tr[x].r);
        tr[x].r=k;
        if(tr[x].son[1]){
            int pos=tr[x].son[1];
            while(tr[pos].son[0]){
                pos=tr[pos].son[0];
            }
            tr[tr[pos].son[0]=y].fa=pos;
            while(pos!=x){
                pushup(pos);
                pos=tr[pos].fa;
            }
        }else{
            tr[tr[x].son[1]=y].fa=x;
        }
        splay(y,0);
        return y;
    }
    pair<int,int> find(int x){
        int pos=root;
        while(true){
            if(x<=tr[tr[pos].son[0]].sub){
                pos=tr[pos].son[0];
            }else{
                x-=tr[tr[pos].son[0]].sub;
                if(x<=tr[pos].r-tr[pos].l+1){
                    return make_pair(pos,tr[pos].l+x-1);
                }
                x-=tr[pos].r-tr[pos].l+1;
                pos=tr[pos].son[1];
            }
        }
    }
    void pop(int x){
        int nxt=next_node(x),lst=last_node(x);
        if(!nxt){
            tr[tr[x].son[0]].fa=0;
            root=tr[x].son[0];
        }else if(!lst){
            tr[tr[x].son[1]].fa=0;
            root=tr[x].son[1];
        }else{
            splay(nxt,0);
            splay(lst,root);
            tr[lst].son[1]=0;
            pushup(lst);
            pushup(nxt);
        }
        tr[x].fa=tr[x].son[0]=tr[x].son[1]=0;
        tr[x].sub=tr[x].r-tr[x].l+1;
    }
    void push_back(int x){
        if(!root){
            root=x;
            return;
        }
        int pos=root;
        while(tr[pos].son[1]){
            pos=tr[pos].son[1];
        }
        tr[tr[pos].son[1]=x].fa=pos;
        while(pos){
            pushup(pos);
            pos=tr[pos].fa;
        }
        splay(x,0);
    }
}s[N];
signed main(){
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++){
        s[i].init((i-1)*m+1,i*m-1);
    }
    s[0].init(m,m);
    for(int i=2;i<=n;i++){
        s[0].push_back(s[0].new_node(i*m,i*m));
    }
    while(q--){
        cin>>x>>y;
        if(y==m){
            auto val=s[0].find(x);
            cout<<val.second<<endl;
            s[0].pop(val.first);
            s[0].push_back(val.first);
            continue;
        }
        auto val=s[x].find(y);
        cout<<val.second<<endl;
        s[x].split(s[x].split(val.first,val.second-1),val.second);
        int pos=s[x].find(y).first;
        s[x].pop(pos);
        s[0].push_back(pos);
        val=s[0].find(x);
        s[0].split(s[0].split(val.first,val.second-1),val.second);
        pos=s[0].find(x).first;
        s[0].pop(pos);
        s[x].push_back(pos);
    }
    return 0;
}
```
完结撒花~
