有趣。

考虑一个根号分治状物，如果 $cnt_x,cnt_y$ 均小于等于 $\sqrt n$ 我们暴力归并两个数的出现位置集合扫一遍即可。

不妨
$cnt_x \geq cnt_y$，当 $cnt_x > \sqrt n$ 时如果我们可以 $O(cnt_y)$ 地回答询问，再记忆化一下即可做到 $O(n \sqrt q)$。

考虑怎么 $O(cnt_y)$ 地回答询问，不妨认为每经过一个 $a_i=x$ 的 $i$ 就让一个计数器加 $1$ 每经过 $a_i=y$ 的 $i$ 就让计数器减 $1$，计数器的值形成了一个折线，折线上两处同高度位置会产生贡献。

显然不能考虑折线上所有位置，考虑进行一些剪枝，首先所有下降的位置可以考虑进来，然后你会发现对于一段极长的上升段，中间有些位置如果在前后都不再出现就可以不考虑，但是怎么找出这些位置呢？

考虑这样一个算法，对于一个极长的下降段，假若是从点 $(x,a)$ 到点 $(y,b)$，你将段前面第一次下降到 $b$ 处的位置到段后面第一次上升到 $a$ 处的位置之间的点全部加入考虑，容易通过归纳证明这样可以覆盖到所有出现了至少两次的位置，求出这些位置的方法是从前往后扫，维护一个计数器，在扫到 $a_i=y$ 的位置时增加 $1$ ，在扫到 $a_i=x$ 时的位置时如果计数器不为 $0$ 就减少 $1$ 否则就跳过这个位置，然后再从后往前扫一遍做类似的事情（注意倒着扫时需要在扫一段极长的上升段时如果给计数器借 $1$ 以处理谷的底端），通过这个处理方法可以得知这样的位置是 $O(cnt_y)$ 个，处理每个位置前面或者后面第一个 $x$ 可以离线后挂到 $x$ 上然后预处理，于是这个题就做到了 $O(q \sqrt n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 3e5+114;
const int maxq =1e6+114;
const int warma = 700;
vector<int> pos[maxn];
int a[maxn],b[maxn];
int dp[maxn];
vector< pair<int,int> > Q[maxn];//y id
int ans[maxq];
int n,q;
int ask(int x,int y){
    int res=-1e18;
    vector<int> vec(pos[x].size()+pos[y].size());
    merge(pos[x].begin(),pos[x].end(),pos[y].begin(),pos[y].end(),vec.begin());
    for(int i=0;i<=2*warma;i++) dp[i]=1e18;
    dp[warma]=0;
    int sum=0,s=0;
    for(int p:vec){
        if(a[p]==x) sum++;
        else sum--;
        s+=b[p];
        res=max(res,s-dp[sum+warma]);
        dp[sum+warma]=min(dp[sum+warma],s);
    }
    return res;
}
int use[maxn];//记忆化
int pre[maxn];//a[i]=x 的位置前缀和
int prect[maxn];
int nxt[maxn];
int lst[maxn];
int vis[maxn];
void work(int x){
    for(int i=0;i<maxn;i++) use[i]=-1e18,dp[i]=1e18;
    for(int i=1;i<=n;i++){
        pre[i]=pre[i-1]+(a[i]==x?b[i]:0);
        prect[i]=prect[i-1]+(a[i]==x);
        lst[i]=(a[i]!=x?lst[i-1]:i);
    }
    nxt[n+1]=n+1;
    for(int i=n;i>=1;i--){
        nxt[i]=(a[i]!=x?nxt[i+1]:i);
    }
    for(pair<int,int> now:Q[x]){
        int y=now.first,id=now.second;
        if(use[y]!=-1e18) ans[id]=use[y];
        else{
            vector<int> vec=pos[y];
            vector<int> ins;
            int sum=0;
            for(int i=0;i+1<pos[y].size();i++){
                sum++;
                int u=pos[y][i];
                while(sum>0&&nxt[u+1]<pos[y][i+1]){
                    ins.push_back(nxt[u+1]);
                    vis[nxt[u+1]]=1;
                    u=nxt[u+1];
                    sum--;
                }
            }
            sum++;
            int u=pos[y].back();
            while(sum>0&&nxt[u+1]<=n){
                ins.push_back(nxt[u+1]);
                vis[nxt[u+1]]=1;
                u=nxt[u+1];
                sum--;
            }
            vector<int> New(vec.size()+ins.size());
            merge(vec.begin(),vec.end(),ins.begin(),ins.end(),New.begin());
            swap(New,vec);
            New.clear();
            ins.clear();
            sum=0;
            for(int i=(int)pos[y].size()-1;i>=1;i--){
                sum+=2;
                int u=pos[y][i];
                while(sum>0&&lst[u-1]>pos[y][i-1]){
                    if(vis[lst[u-1]]==0){
                        ins.push_back(lst[u-1]);
                    }
                    vis[lst[u-1]]=1;
                    u=lst[u-1];
                    sum--;
                }
                if(sum>0) sum--;
            }
            sum+=2;
            u=pos[y][0];
            while(sum>0&&lst[u-1]>=1){
                if(vis[lst[u-1]]==0){
                    ins.push_back(lst[u-1]);
                }
                vis[lst[u-1]]=1;
                u=lst[u-1];
                sum--;
            }
            reverse(ins.begin(),ins.end());
            New.resize(vec.size()+ins.size());
            merge(vec.begin(),vec.end(),ins.begin(),ins.end(),New.begin());
            swap(New,vec);
            New.clear();
            ins.clear();
            for(int p:vec) vis[p]=0;
            dp[pos[y].size()]=0;
            sum=0;
            int s=0;
            int res=-1e18;
            for(int p:vec){
                if(a[p]==y) sum--;
                if(a[p]==y) s+=b[p];
                res=max(res,s+pre[p]-dp[sum+prect[p]+pos[y].size()]);
                dp[sum+prect[p]+pos[y].size()]=min(dp[sum+prect[p]+pos[y].size()],s+pre[p]);
            }
            sum=0;
            for(int p:vec){
                if(a[p]==y) sum--;
                dp[sum+prect[p]+pos[y].size()]=1e18;
            }
            dp[pos[y].size()]=1e18;
            use[y]=res;
            ans[id]=res;
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        pos[a[i]].push_back(i);
    }
    for(int i=1;i<=n;i++) cin>>b[i];
    for(int i=1;i<=q;i++){
        int x,y;
        cin>>x>>y;
        if(pos[x].size()<pos[y].size()||(pos[x].size()==pos[y].size()&&x<y)) swap(x,y);
        if(pos[x].size()<=warma) ans[i]=ask(x,y);
        else Q[x].push_back(make_pair(y,i));
    }
    for(int i=1;i<=n;i++){
        if(Q[i].size()>0) work(i);
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
