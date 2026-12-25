### 题面展示

给一个长度为 $n$ 的序列，$q$ 次询问，每次给出一个区间 $[l,r]$，问区间内有几个数 $i$ 满足区间 $[l,i-1]$ 中小于 $a_i$ 的数的数量少于 $k$。

### 解题思路

如果第 $i$ 位能贡献 $[l,r]$ 的询问，当且仅当：

- $l \le i \le r$。
- $[l,i]$ 中不大于 $a_i$ 的数不超过 $k$ 个。

  换种方式形容就是：$[l,i]$ 区间内的第 $k$ 小数不大于 $a_i$。

众所周知，$[l,i]$ 区间内的第 $k$ 小显然不小于 $[l-1,i]$ 区间内的第 $k$ 小。

于是你想到对于每个 $i$，二分找到满足条件的最小的 $l$。

但如果你在 check 时选择主席树求区间第 $k$ 小，会变成常数很大的 $O(q \log^2 n)$。

你注意到一种更好的想法：

开一个线段树，按照 $a_i$ 从小到大的顺序，将线段树上的第 $i$ 位 $+1$。

当你加到 $a_i$ 时，$[l,r]$ 内不大于 $a_i$ 的数的数量自然就是线段树在 $[l,r]$ 区间内的和。

这时你想线段树二分。

你先求出 $[r+1,n]$ 区间内的和 $x$。

然后你发现你要找到线段树的最长后缀，满足下面的条件：

- 线段树在这个最长后缀上的和不大于 $k+x$。

这就可以线段树二分了。

~~往上翻，看看你求出了什么。~~

你对每个 $i$，求出了它能贡献的区间的最小左端点。令其为 $c_i$。

你有一个区间 $[l,r]$，你想知道有多少个位置能贡献它。

其实你就是想知道区间中有多少个 $i$，满足 $c_i \ge l$。

你满心欢喜地上了主席树，$O(n \log n)$ 地做了这道题。

但是你发现你被卡常了。你卡了一个小时没有结果，这是你想起这里主席树是可以换成离线树状数组维护的。

然后你就 700ms 通过了这题。

### 代码展示

```cpp
#include<bits/stdc++.h>
#define x first
#define y second
using namespace std;

int n,k,q,a[1000005];
int tx[4000005];
void Add(int rt,int l,int r,int k,int x){
    if (l>k||r<k)return;
    if (l==r){
        tx[rt]+=x;
        return;
    }
    int mid=(l+r)>>1;
    Add((rt<<1),l,mid,k,x);
    Add(((rt<<1)|1),mid+1,r,k,x);
    tx[rt]=tx[rt<<1]+tx[(rt<<1)|1];
}
int sum(int rt,int l,int r,int L,int R){
    if (l>R||r<L)return 0;
    if (l>=L&&r<=R)return tx[rt];
    int mid=(l+r)>>1;
    return sum((rt<<1),l,mid,L,R)+sum(((rt<<1)|1),mid+1,r,L,R);
}
pair<int,int> b[1000005];
int find(int rt,int l,int r,int K){//找到与区间右端点之间不大于K 的最小点
    
    if (l==r){
        if (K<tx[rt])return -1;
        return l;
    }
    int mid=(l+r)>>1;
    if (tx[(rt<<1)|1]>K)return find(((rt<<1)|1),mid+1,r,K);
    else {
        int res=find((rt<<1),l,mid,K-tx[(rt<<1)|1]);
        if (res==-1)return mid+1;
        else return res;
    }
}

int c[1000005];
int C[1000005],l[1000005],r[1000005];
void add(int k){
    for (int i=k;i<=n;i+=(i&-i))C[i]++;
}
int sum(int k){
    int ans=0;
    for (int i=k;i;i-=(i&-i))ans+=C[i];
    return ans;
}
int vis[1000005],ans[1000005];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    uread(n),uread(k),uread(q);
    for (int i=1;i<=n;i++){
        uread(a[i]);b[i].x=a[i],b[i].y=i;
    }
    sort(b+1,b+1+n);
    for (int i=1;i<=n;i++){
        Add(1,1,n,b[i].y,1);
        int ex=sum(1,1,n,b[i].y+1,n);
        int res=find(1,1,n,k+ex);
        c[b[i].y]=res;
    }
    vector<pair<int,int> > V;
    for (int i=1;i<=q;i++){
        uread(l[i]),uread(r[i]);
        V.push_back({l[i]-1,i});
        V.push_back({r[i],i});
    }
    sort(V.begin(),V.end());
    int j=0;
    for (pair<int,int> i:V){
        while (j<i.first){
            ++j;add(c[j]);
        }
        if (vis[i.second]){
            ans[i.second]+=sum(l[i.second]);
        }
        else {
            vis[i.second]=1;
            ans[i.second]-=sum(l[i.second]);
        }
    }
    for (int i=1;i<=q;i++){
        uwrite(ans[i]);endl();
    }
    close();
    return 0;
}
```
