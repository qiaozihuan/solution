## 题目分析

考虑第一问，你需要求权值第 $k$ 小。考虑先排序 $a$ 得到 $b$，把集合分成 $n$ 类表示第 $i$ 类表示最大选取了 $b_i$，我们可以通过选 $i+1$，并决策是否删除 $i$ 来推出新的集合。新集合一定更大，可以类似 Dijkstra 用堆维护。

第二问先求出权值比第一问答案小的集合数。方法和第一问类似。然后问题变成就字典序第 $x$ 小的集合，满足集合权值为 $y$。考虑暴力，通过剪枝可以保证每次搜索到的情况一定对应至少一个集合满足权值不超过答案。但是这样时间复杂度其实不对，是 $O(nk)$ 的，因为每个集合其实搜了 $n$ 步，可以二分 ST 表优化，这样跳到下一个可行的集合最多 $O(\log n)$。

总时间复杂度 $O(n\log n+k\log(n+k))$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e6+1;
int n,k,a[N],b[N],st[N][21],ans1,rk,cnt,fl;
vector<int>ans2;
int qmin(int l,int r){
    int len=__lg(r-l+1);
    return min(st[l][len],st[r-(1<<len)+1][len]);
}
int qkth(){
    priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >q;
    int cnt=0;
    q.push({0,0});
    while(!q.empty()){
        auto[d,u]=q.top();
        q.pop();
        if((++cnt)==k)
            return d;
        if(u+1<=n){
            if(u)
                q.push({d+b[u+1]-b[u],u+1});
            q.push({d+b[u+1],u+1});
        }
    }
    return 165165270210079086400226121;
}
int qval(int x){
    priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >q;
    int cnt=0;
    q.push({0,0});
    while(!q.empty()){
        auto[d,u]=q.top();
        q.pop();
        if(d<x)
            cnt++;
        else
            break;
        if(u+1<=n){
            if(u)
                q.push({d+b[u+1]-b[u],u+1});
            q.push({d+b[u+1],u+1});
        }
    }
    return cnt;
}
int get_nxt(int l,int r,int val){
    if(l>r)
        return r+1;
    int lp=l,rp=r;
    while(lp<rp){
        int mid=midpoint(lp,rp);
        if(qmin(l,mid)<=val)
            rp=mid;
        else
            lp=mid+1;
    }
    return qmin(l,rp)<=val?rp:r+1;
};
void dfsans(int st,int sum){
    if(sum==ans1&&rk+(++cnt)==k){
        fl=1;
        return;
    }
    for(int nxt=get_nxt(st+1,n,ans1-sum);nxt<=n&&!fl;nxt=get_nxt(nxt+1,n,ans1-sum)){
        if(sum+a[nxt]>ans1)
            continue;
        ans2.push_back(nxt);
        dfsans(nxt,sum+a[nxt]);
        if(!fl)
            ans2.pop_back();
        else
            return;
    }
    return;
}
string run(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        st[i][0]=b[i]=a[i];
    }
    for(int j=1;j<=20;j++)
        for(int i=1;i<=n;i++){
            st[i][j]=st[i][j-1];
            if(i+(1<<(j-1))<=n)
                st[i][j]=min(st[i][j],st[i+(1<<(j-1))][j-1]);
        }
    sort(b+1,b+n+1);
    rk=qval(ans1=qkth());
    dfsans(0,0);
    println("{}",ans1);
    for(auto p:ans2)
        print("{} ",p);
    return"H17";
}
string H17=run();
signed main(){    
    return 0;
}
```
