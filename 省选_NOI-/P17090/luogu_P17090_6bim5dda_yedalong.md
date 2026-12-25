成笨蛋了呵呵呵。

我们来稍微玩一下这个操作的特性。第一步是要判断 $x$ 与 $f$ 的关系，如果 $x>f$ 就会把 $f$ 踢掉换成 $x$，这里隐藏的信息其实就是 $f$ 一定是当前的最大值。也就是说，对于一个 $i\in[l,r]$，如果存在 $j\in[l,i)$ 使得 $a_j>a_i$，那这个 $i$ 一定会滚到队尾去。但是到队尾还要在判一次，只有当 $x\le b$ 的时候才会产生 $1$ 的贡献。

由 Subtask 4 得到启发，我们将 $[l,r]$ 中的“当前最大值”（也就是对于一个 $i$，不存在 $j\in[l,i)$，使得 $a_j>a_i$）踢掉以后，剩下的都是依次排到队尾，然后我们在计算一下相邻之间左边小于等于右边的这样的邻居有多少个就可以了。

我们来思考一下该如何踢掉“当前最大值”。不妨考虑使用一个数组来记录 $i$ 左边第一个大于 $a_i$ 的位置在哪里（如果没有，记为 $0$），记为 $pre$（注：这里的 $pre$ 使用树状数组可以很好维护）。如果 $pre_i<l$，这就说明在 $[l,r]$ 之中，$i$ 就是“当前最大值”。这时候就启发我们离线。按 $l$ 从小到大排序，依次踹出去“当前最大值”，其实最主要的是注意到这样子踹出去的“当前最大值”一定不会回来。接下来呢，我们只需要统计剩下的地方满足前面说的关系的邻居有多少个，怎么维护呢？其实仔细观察的同学就会发现，这个其实就是链表啊！把“当前最大值”踹出去以后不就是相当于在这个链表上面删除这个点吗？其实也可以使用 `set` 维护前驱后继也可以。然后我们只需要使用一棵树状数组在踹出去的时候维护答案的变化即可，时间复杂度 $O((q+n)\log n)$，有一些细节，看不懂的部分可以参考代码，自认为代码写得比较清晰。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N=5e5+5;
struct node{int l,r,id;}qry[N];
bool cmp(node a,node b){return a.l<b.l;}
int n,m,q,l,r,a[N],tree[N],pre[N],ans[N],tot;
vector<int> b,T[N];
map<int,int> mp;
set<int> s;
inline int lowbit(int x){return x&-x;}
void upd_max(int x,int y){while(x<=n) tree[x]=max(tree[x],y),x+=lowbit(x);}
int get_max(int x){int res=0;while(x) res=max(res,tree[x]),x-=lowbit(x);return res;}
void upd_sum(int x,int y){while(x<=n) tree[x]+=y,x+=lowbit(x);}
int get_sum(int x){int res=0;while(x) res+=tree[x],x-=lowbit(x);return res;}
int get_pro(int x){auto tmp=s.upper_bound(x);if(tmp==s.begin()) return -1;tmp--;return *tmp;}
int get_suf(int x){auto tmp=s.upper_bound(x);if(tmp==s.end()) return -1;return *tmp;}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i = 1;i<=n;i++)
        cin>>a[i],
        b.push_back(a[i]);
    sort(b.begin(),b.end());
    b.erase(unique(b.begin(),b.end()),b.end());
    for(int i = 0;i<b.size();i++) mp[b[i]]=i+1;
    for(int i = 1;i<=n;i++) a[i]=mp[a[i]];
    m=b.size();
    for(int i = 1;i<=n;i++)
        pre[i]=get_max(m-a[i]+1),
        upd_max(m-a[i]+1,i),
        T[pre[i]].push_back(i);
    for(int i = 1;i<=q;i++) cin>>l>>r,qry[i]={l,r,i};
    sort(qry+1,qry+1+q,cmp);
    memset(tree,0,sizeof tree);
    for(int i = 2;i<=n;i++) if(a[i]<=a[i-1]) upd_sum(i,1);
    for(int i = 1;i<=n;i++) s.insert(i);
    for(int i = 1;i<=q;i++){
        while(tot<qry[i].l){
            for(auto i:T[tot]){
                s.erase(i);
                int t1=get_pro(i),t2=get_suf(i);
                if(t1!=-1&&a[i]<=a[t1]) upd_sum(i,-1);
                if(t2!=-1&&a[t2]<=a[i]) upd_sum(t2,-1);
                if(t1!=-1&&t2!=-1&&a[t2]<=a[t1]) upd_sum(t2,1);
            }
            tot++;
        }
        ans[qry[i].id]=get_sum(qry[i].r);
        if(!s.empty()&&*s.begin()<=qry[i].r)
            ans[qry[i].id]++;
    }
    for(int i = 1;i<=q;i++) cout<<ans[i]+1<<'\n';
    return 0;
}
