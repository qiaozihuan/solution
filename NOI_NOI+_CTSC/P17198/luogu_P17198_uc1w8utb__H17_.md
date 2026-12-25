## 前言

这个题太难了，还是写个题解吧。

获得了 [Deamer](/user/585962) 的帮助，一定程度上参考了 [这个题解](/article/a0o0v9wr)，问了 ChatGPT 一些问题（人的贡献远大于 GPT）。

爆标成功，是目前所有做法中时间复杂度最低的做法，但是跑的并不是最快的，因为我写的常数不是很小。

## 题目分析

显然结论：应该先把 $a,b$ 尽量扩展到 $l,r$ 使得不能动弹，显然这样的 $l,r$ 唯一。然后判断与 $c,d$ 的大小关系即可。

我们先考虑平方暴力，这个大家都知道应该左右轮流随便扩展。有许多人其实想的是一个方向一次尽量扩展到尽头。但是由于问题是轮流这个过程的限制变化不太好，而并非走的太近了，所以我们不妨尽量规避限制。因此从另一个角度我们设计了一个平方做法：对于 $i$ 维护 $reqa_i-1$ 表示向左跳到一个 $i$ 左边的位置至少需要后退到哪里（减一的原因是此时 $reqa$ 的实际意义是要求右端点的最小合法值，**这里是指固定右端点，不能先调整右边**）。类似地，右边也维护一个 $reqb_i$ 表示向右的东西。这个暴力维护 $(l,r)$，如果满足 $reqa_l\le r$ 就把 $l$ 向左移动（你其实可以把 $l$ 左移到某个位置拆成 $l\to l-1$，然后 $l-1\to l-2$，实现的话只需要转圈圈就行）。也就是 $reqa_l\le r$ 那么 $l\gets l-1$，然后如果不符合的话类似的运动 $r$。

但是你考虑 $l$ 不能直接快速跳，因为 $r$ 可以在这个过程中乱动。我们尝试找到 $l\to l-1$，$r$ 满足什么条件使得**即使允许 $r$ 先调整**（和上文的固定对应，我这里理解了好久），也无法让 $l$ 操作成功。显然此时的要求就是 $r<reqa_l$，考虑 $r$ 可以变大（类似的我们也认为只变为 $r+1$，两者等价），因此只需要限制 $reqb_r<l$。有很多个怎么办？取最后一个，因为左边如果能扩展到其右边就与 $r\to r+1$ 不能扩展矛盾了。我们记这个位置为 $lima_l$，类似的镜像的我们记为 $limb_r$。

也就是说左端点在 $l$ 如果 $r\le lima_l$，那么 $l$ 一定不能跳到左边。因此 $l,r$ 之间的限制就解开了，你求答案的时候只需要从右往左一个个扩展直到第一个 $l\le a$ 且 $b\le lima_l$（也就是第一个扩展不了的地方），于是你求出来 $l$ 了。$r$ 对称的求即可。

考虑维护这几个东西：第一个就是 $req$，这里以 $reqa$ 为例，这个你发现一个从更右边的出发的跳板，但是跳的更近一定无用的。于是你直接单调栈优化这个寻找的过程即可。时间复杂度 $O(n)$

考虑 $lim$，这个 $lima_i=\max\{j<reqa_i:reqb_j<i\}$ 随着 $i$ 减小，对 $reqb$ 的限制变的严格了，考虑排序之后把问题转化为：删数，查询不超过某个数的最大没被删除的数。这个直接并查集优化链表维护删除的过程。这里是 $O(n\alpha n)$ 的。

类似地考虑询问，$L(a, b) = \max\{x \le a : lima_x\ge b\}$，这个也把询问按照 $b$ 排序，$b$ 增大的时候把不符合 $lima$ 要求的的数删去，然后类似地查询。这部分 $O(n\alpha n+q)$。

排序需要写桶排序，并查集需要按秩合并和路径压缩，因此需要维护一个权值。

因此最后加上输入的时间复杂度，程序总时间复杂度为 $O(n\alpha n+m+q)$。


## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=2e5+2,Q=5e5+1;
int n,m,q,jumpa[N],jumpb[N],reqa[N],reqb[N],lima[N],limb[N],ansl[Q],ansr[Q];
array<int,4>queries[Q];
void calc_req(){
    for(int i=n;i>=1;i--){
        static stack<int>st;
        while(!st.empty()&&jumpa[st.top()]>=jumpa[i])
            st.pop();
        st.push(i);
        while(!st.empty()&&jumpa[st.top()]>=i)
            st.pop();
        if(st.empty())
            reqa[i]=n+1;
        else
            reqa[i]=st.top()+1;
    }
    for(int i=1;i<=n;i++){
        static stack<int>st;
        while(!st.empty()&&jumpb[st.top()]<=jumpb[i])
            st.pop();
        st.push(i);
        while(!st.empty()&&jumpb[st.top()]<=i)
            st.pop();
        if(st.empty())
            reqb[i]=0;
        else
            reqb[i]=st.top()-1;
    }
    return;
}
void calc_lim(){
    static vector<int>buc[N];
    static int fa[N],siz[N],mv[N];
    auto init=[&]()->void{
        for(int i=0;i<=n+1;i++)
            buc[i].clear();
        for(int i=0;i<=n+1;i++)
            fa[i]=mv[i]=i,siz[i]=1;
        return;
    };
    auto findfa=[&](int x)->int{
        static vector<int>path;
        path.clear();
        while(x!=fa[x]){
            path.push_back(x);
            x=fa[x];
        }
        for(auto p:path)
            fa[p]=x;
        return x;
    };
    init();
    for(int j=1;j<=n;j++)
        buc[reqb[j]].push_back(j);
    for(int i=n,cur=n+1;i>=1;i--){
        while(cur>=i){
            for(auto j:buc[cur]){
                int nfa=findfa(j-1);
                j=findfa(j);
                if(siz[j]>siz[nfa])
                    swap(j,nfa);
                fa[j]=nfa,siz[nfa]+=siz[j],mv[nfa]=min(mv[nfa],mv[j]);
            }
            cur--;
        }
        lima[i]=mv[findfa(reqa[i]-1)];
    }
    init();
    for(int j=1;j<=n;j++)
        buc[reqa[j]].push_back(j);
    for(int i=1,cur=0;i<=n;i++){
        while(cur<=i){
            for(auto j:buc[cur]){
                int nfa=findfa(j+1);
                j=findfa(j);
                if(siz[j]>siz[nfa])
                    swap(j,nfa);
                fa[j]=nfa,siz[nfa]+=siz[j],mv[nfa]=max(mv[nfa],mv[j]);
            }
            cur++;
        }
        limb[i]=mv[findfa(reqb[i]+1)];
    }
    return;
}
void calc_ans(){
    static vector<int>bucq[N],buc[N];
    static int fa[N],siz[N],mv[N];
    auto init=[&]()->void{
        for(int i=0;i<=n+1;i++)
            buc[i].clear(),bucq[i].clear();
        for(int i=0;i<=n+1;i++)
            fa[i]=mv[i]=i,siz[i]=1;
        return;
    };
    auto findfa=[&](int x)->int{
        static vector<int>path;
        path.clear();
        while(x!=fa[x]){
            path.push_back(x);
            x=fa[x];
        }
        for(auto p:path)
            fa[p]=x;
        return x;
    };
    init();
    for(int i=1;i<=q;i++)
        bucq[queries[i][1]].push_back(i);
    for(int j=1;j<=n;j++)
        buc[lima[j]].push_back(j);
    for(int b=1,cur=0;b<=n;b++)
        for(int a;auto id:bucq[b]){
            a=queries[id][0];
            while(cur<b){
                for(auto j:buc[cur]){
                    int nfa=findfa(j-1);
                    j=findfa(j);
                    if(siz[j]>siz[nfa])
                        swap(j,nfa);
                    fa[j]=nfa,siz[nfa]+=siz[j],mv[nfa]=min(mv[nfa],mv[j]);
                }
                cur++;
            }
            ansl[id]=mv[findfa(a)];
        }
    init();
    for(int i=1;i<=q;i++)
        bucq[queries[i][0]].push_back(i);
    for(int j=1;j<=n;j++)
        buc[limb[j]].push_back(j);
    for(int a=n,cur=n+1;a>=1;a--)
        for(int b;auto id:bucq[a]){
            b=queries[id][1];
            while(cur>a){
                for(auto j:buc[cur]){
                    int nfa=findfa(j+1);
                    j=findfa(j);
                    if(siz[j]>siz[nfa])
                        swap(j,nfa);
                    fa[j]=nfa,siz[nfa]+=siz[j],mv[nfa]=max(mv[nfa],mv[j]);
                }
                cur--;
            }
            ansr[id]=mv[findfa(b)];
        }
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        jumpa[i]=jumpb[i]=i;
    for(int x,y;m;m--){
        cin>>x>>y;
        jumpa[x]=min(jumpa[x],y),jumpb[x]=max(jumpb[x],y);
    }
    calc_req(),calc_lim();
    cin>>q;
    for(int i=1;i<=q;i++){
        int a,b,c,d;
        cin>>a>>b>>c>>d;
        queries[i]={a,b,c,d};
    }
    calc_ans();
    for(int id=1;id<=q;id++){
        auto[a,b,c,d]=queries[id];
        if(ansl[id]<=c&&d<=ansr[id])
            println("YES");
        else
            println("NO");
    }
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
