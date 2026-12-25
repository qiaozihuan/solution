# P12104 题解
## 前情提要：
这是一道非常好的构造题，模拟赛时没有想到什么好的做法，赛后仔细想想，发现一种比较简单的做法。

## 题意分析
[题目传送门](https://www.luogu.com.cn/problem/P12104) 

有一棵 $2n$ 个节点的树，有 $n$ 种服务，每种服务放置在两个不同的点上。可以对任意两个点进行交换，每个点只能交换一次。要构造一种交换方式，使得最终树上，相同服务直接相连的对数最多。

## 思路分析 1
对数最多我们可以想到什么？最大匹配。可是本蒟弱只会二分图的匹配。树的这个怎么做？我们可以考虑从叶子结点开始贪心，每次和父亲节点进行匹配。为什么这样是对的呢？我们考虑如果自己不匹配，去父亲匹配，这个点省略了，一定不会更优。这时候又出现了一个新问题？这样贪心下来的边。一定在后续交换能达到吗？我们看到题目说的是任意两点，非常自由，所以，树上贪心选出来的匹配边，一定是最大的且后续一定可以构造出来。
## 思路分析 2
知道了哪几条边是我们要的匹配边，怎么构造交换呢？只有这么点东西去做显然没有什么前途。我们思考题目中还有什么没有用到的信息。发现服务编号并没有用到，我们思考这个东西对我们有什么帮助，我们发现最终的答案会使得这写配对信息都放在之前的匹配边的两端，我们尝试把匹配边，和服务配对信息放到一个图里。

图中：黑色的边是树上的匹配边，红色边是服务配对（暂时叫他服务边）。下图展示的是第一组样例（省略组数 $T$）。
```cpp
2
1 2 2 1
1 2
2 3
3 4
```
这是树最开始的样子（这不是链吗 QAQ 不管）。
![](https://cdn.luogu.com.cn/upload/image_hosting/25u1h90r.png)
黑色描出来的边是贪心的匹配边。

红色的是服务边。把他们放到同一个图里后变成了一个红黑交替的环。
![](https://cdn.luogu.com.cn/upload/image_hosting/1sacw4md.png)
这是特殊例子吗？我们多玩几个样例就会发现这是普遍存在的特点。原因是每个点至多有一条匹配边。一定只有一条服务边。放在同一个图里一定会是红黑交替的。而且几组样例下来我们会发现只有链或者是环的形状。一般来说，环的处理方法是断环为链。
## 思路分析 3
我们以链为例子，观察怎么通过交换操作变成我们想要的东西。（点上标号为服务编号）。
![](https://cdn.luogu.com.cn/upload/image_hosting/aklw15mb.png)
我们把边抽离出来。

我们希望让红色边上的两点转移到同一条黑色边上。

我们发现从中间讲整条链分开因为是红黑交替的，以分割线为对称轴的两半部分正好是黑对红，红对黑。那我们只用让整条链镜像一下就好了！于此同时我们发现镜像交换每个点也只会交换一次！满足题目要求，真是普天同庆 qwq。
![](https://cdn.luogu.com.cn/upload/image_hosting/knpwn98c.png)
对于处理链的补充说明：由于我们 dfs 时候可能从任意一个点进入所以我们还要从相同的点再进入一次只不过是朝向另一端，最后要注意处理一个点多次被记录的情况。

对于环来说也是同理。
![](https://cdn.luogu.com.cn/upload/image_hosting/qze19o6y.png)
只不过我们要考虑从哪把环断开。
![](https://cdn.luogu.com.cn/upload/image_hosting/266e7c22.png)
其实就是两种情况，以红边开始，或者是以黑边开始。
其实两种都可以只是处理方式不同，我用的是以红边开始。

这里再处理的时候分享两个没用过的函数（某大佬告诉我的）。
```cpp
vector<int> v;
rotate(v.begin(),v.begin()+1,v.end());
```
第一个和第三个参数是要旋转的开头和结尾地址，中间函数是在旋转后要放到起始位置的元素位置。比手写快多了。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。

在这里我们只需要 ```rotate``` 至多 $1$ 次所以完全可以接受。

运用了时间（运行时间）换时间（考场时间）的思路 AwA。
```cpp
vector<int> v;
v.pop_back();
```
这个函数可以用于快速弹出队尾，用于处理重复算某个点的情况。时间复杂度$O(1)$，比 ```erase``` 的 $O(n)$ 快多了！

## AC 代码（直接跳这是不允许的啊喂！）
```cpp
//
//  p12104.cpp
//  OI
//
//  Created by wlzx on 2026/8/14.
//

#include<bits/stdc++.h>
using namespace std;
const int N=2e5+20;
int col[N];
vector<int>T[N];
queue<int>q;
bool Match[N];
int Max=0;
int n;
vector<int> G[N];
vector<pair<int,int> >ans;
bool iss(int u,int v){
    int c1=col[u],c2=col[v];
    return c1==c2;
}
void dfs(int u,int fa){
    for(int v:T[u]){
        if(v==fa)continue;
        dfs(v,u);
    }
    if((!Match[u])&&(!Match[fa])&&(u!=fa)){
        Max++;
        Match[u]=fa;
        Match[fa]=u;
       if(iss(u,fa))return;
        G[u].push_back(fa);
        G[fa].push_back(u);//连匹配边；
    }
    return;
}
pair<int,int> serve[N];//服务边。
bool vis[N];
void init(){
    for(int i=0;i<=2*n;i++){
        vis[i]=0;
        col[i]=0;
        Match[i]=0;
        serve[i]={0,0};
    }
    ans.clear();
    for(int i=0;i<=2*n;i++){
        T[i].clear();
        G[i].clear();
    }
    while(!q.empty()){
        q.pop();
    }
    Max=0;
    
}
void solve(){
    init();
    //int n;
    cin>>n;
    for(int i=1;i<=2*n;i++){
        cin>>col[i];
        if(serve[col[i]].first==0){
            serve[col[i]].first=i;
        }
        else{
            serve[col[i]].second=i;
        }
    }
    int u,v;
    for(int i=1;i<2*n;i++){
        cin>>u>>v;
        T[u].push_back(v);
        T[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        int v=serve[i].first,u=serve[i].second;
        G[u].push_back(v);//服务边
        G[v].push_back(u);//服务边；
    }
    dfs(1,1);
    //Max是最大匹配；
    
    for(int i=1;i<=2*n;i++){
        if(vis[i])continue;
        int cur=i,fa=i;
        bool iscir=0;
        vector<int> seq,back;
        while(1){
            //cout<<i<<']';
            vis[cur]=1;
            seq.push_back(cur);
            int nxt=-1;
            for(int v:G[cur]) if(v!=fa){nxt=v;break;}
            if(nxt==-1)break;
            if(vis[nxt]==1){
                iscir=1;
                seq.push_back(nxt);
                break;
            }
            fa=cur;
            cur=nxt;
        }
        if(!iscir){
            cur=i;
            fa=seq.size()>1?seq[1]:0;
            while(1){
                vis[cur]=1;
                back.push_back(cur);
                int nxt=-1;
                for(int v:G[cur]) if(v!=fa){nxt=v;break;}
                if(nxt==-1)break;
                fa=cur;cur=nxt;
            }
            reverse(back.begin(),back.end());
            back.pop_back();
            vector<int>full=back;
            for(int i=0;i<seq.size();i++){
                full.push_back(seq[i]);
            }
            seq.swap(full);
        }
        //镜像反转
        int L;
        //cout<<"ASD";
        if(iscir){
            //cout<<"asd";
            seq.pop_back();
            L=(int)seq.size()/2;
            if(!iss(seq[0],seq[1])){
                rotate(seq.begin(),seq.begin()+1,seq.end());
            }
            for(int i=1;i<=L-1;i++){
                ans.push_back({seq[i],seq[2*L-i]});
            }
        }
        else{
            L=(int)seq.size()/2;
            for(int i=1;i<=L-1;i++){
                ans.push_back({seq[i],seq[2*L-i]});
            }
        }
    }
    cout<<ans.size()<<"\n";
    for(int i=0;i<ans.size();i++){
        cout<<ans[i].first<<" "<<ans[i].second<<"\n";
    }
}
int main(){
    int T;
    cin>>T;
    while(T--){
        solve();
    }
    return 0;
}

```
最后有什么问题随时来问我呀。我随时都在 QAQ。
