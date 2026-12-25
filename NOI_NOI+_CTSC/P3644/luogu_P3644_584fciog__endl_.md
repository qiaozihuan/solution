#### 前言

截至目前（2026.7.13），本题解做法是洛谷最优解，且不需要数据结构维护。

### 题意

给你一条河同侧或者异侧的 $n$ 对点的位置 $s_i,t_i$，你在河上修 $k$ 座桥，使得每对点能到达的距离和最小，注意走桥也算 $1$ 的距离。$1 \le n \le 10^5,1 \le k \le 2,0 \le s_i,t_i \le 10^9$。

### 做法

首先考虑 $k=1$，这是经典结论。对于同侧的点对，直接计算两点之间的距离；对于异侧的点对，把桥建在所有端点的中位数位置即可。

接下来考虑 $k=2$。

我们把每个异侧点对看成一条线段，并按照线段中点的位置从小到大排序。那么最优方案一定可以看成：前面一部分人走第一座桥，后面一部分人走第二座桥。

于是枚举这个断点，设断点在 $i$，那么前 $i$ 条线段走第一座桥，后面的线段走第二座桥。

到这里其他题解就直接上数据结构了，这里给一种新做法。

考虑如何快速求出每个断点的答案。

假设现在枚举到前 $i$ 条线段，它们都走第一座桥。那么一共会产生 $2i$ 个端点，而桥建在这些端点的中位数处最优。

由于我们已经按照线段中点的位置排序，所以随着 $i$ 不断增大，中位数的位置也是单调向右移动的。

因此不需要每次重新求一遍中位数，只需要在上一次答案的基础上继续更新。

假设当前桥的位置为 $x$，现在桥向右移动一段距离 $d$。

对于桥左边的每个端点，它到桥的距离会增加 $d$；对于桥右边的每个端点，它到桥的距离会减少 $d$。

假设当前桥左边一共有 $l$ 个端点，右边一共有 $r$ 个端点，那么桥向右移动 $d$ 后，答案的变化量就是 $(l-r)d$。

因此，只要知道当前桥两边各有多少个端点，就可以直接从上一个答案推出新的答案。

又因为中位数的位置单调向右，所以整个过程中桥只会不断右移，每个离散化后的端点最多经过一次，因此所有前缀答案可以在线性时间内求出。

同理，再从右往左扫一遍，就可以求出所有后缀只使用一座桥时的最小答案。

最后枚举断点 $i$：

- 前 $i$ 条线段走第一座桥；
- 后面的线段走第二座桥。

取所有断点中的最小值即可。

除此之外，每个异侧点对都必须经过一次桥，而桥本身长度为 $1$，因此最后还需要额外加上异侧点对的数量。

因此时间复杂度为 $O(n \log n)$，瓶颈在排序，其他都是线性的。

### Code.

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int k,n;
pair<int,int>a[100005];
pair<int,int>b[100005];
int sum2[100005];
int cnt;
map<int,int>mp;
bool flag[100005];
int sum[100005];
vector<int>v;
int ans;
int mx;
bool cmp(pair<int,int>x,pair<int,int>y){
    return x.first+x.second<y.first+y.second;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>k>>n;
    for(int i=1;i<=n;i++){ 
        char c1,c2;
        cin>>c1>>a[i].first>>c2>>a[i].second;
        if(a[i].first>a[i].second) swap(a[i].first,a[i].second);
        if(c1!=c2){
            v.push_back(a[i].first);
            v.push_back(a[i].second);
            b[++cnt]=a[i];
        }
        else{
            ans+=a[i].second-a[i].first;
            flag[i]=1;
        }
        mx=max({mx,a[i].first,a[i].second});
    }
    if(k==1){
        if(v.size()){
            sort(v.begin(),v.end());
            int id=v[v.size()/2];
            for(int i=1;i<=n;i++){
                if(flag[i]) continue;
                ans=ans+(abs(a[i].first-id)+abs(a[i].second-id)+1);
            }
        }
        cout<<ans;
    }
    else{
        sort(b+1,b+cnt+1,cmp);
        sort(v.begin(),v.end());
        v.erase(unique(v.begin(),v.end()),v.end());
        if(!cnt){
            cout<<ans;
            return 0;
        }
        int p=0;
        int s=0;
        int nw=0;
        sum[0]=0;
        for(int i=1;i<=cnt;i++){
            int L=b[i].first;
            int R=b[i].second;
            nw+=abs(L-v[p])+abs(R-v[p]);
            mp[L]++;
            mp[R]++;
            s+=(L<=v[p]);
            s+=(R<=v[p]);
            while(s<i){
                nw+=(2*s-2*i)*(v[p+1]-v[p]);
                p++;
                s+=mp[v[p]];
            }
            sum[i]=nw;
        }
        mp.clear();
        p=v.size()-1;
        s=0;
        nw=0;
        sum2[cnt+1]=0;
        for(int i=cnt;i>=1;i--){
            int L=b[i].first;
            int R=b[i].second;
            int num=cnt-i+1;
            nw+=abs(L-v[p])+abs(R-v[p]);
            mp[L]++;
            mp[R]++;
            s+=(L>=v[p]);
            s+=(R>=v[p]);
            while(s<num){
                nw+=(2*s-2*num)*(v[p]-v[p-1]);
                p--;
                s+=mp[v[p]];
            }
            sum2[i]=nw;
        }
        int res=9e18;
        for(int i=0;i<=cnt;i++){
            res=min(res,sum[i]+sum2[i+1]);
        }
        cout<<ans+cnt+res<<"\n";
    }
    return 0;
}
```
