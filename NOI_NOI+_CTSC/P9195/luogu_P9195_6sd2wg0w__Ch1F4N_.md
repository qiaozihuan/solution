简单题。

整个问题看上去不好下手，于是考虑先从一些角度看问题以寻找有解的充分或者是必要条件。

由于可以对被填满的层做消除，尝试将所有列调整到一个高度相同且没有空出来的夹层的状态，不妨记 $a_i$ 表示第 $i$ 列骨牌数量，我们可以做的操作有区间 $a_i$ 加 $1$，单点 $a_i$ 加 $k$ 以及某些情况下可以使得所有 $a_i$ 减去 $1$。

不妨记 $d_i$ 表示 $a_i - a_{i-1}$，根据上文，有解的必要条件是 $z \not = 1$ 且 $z \not = (n+1) \bmod k$ 时有 $\sum_{z + i \times k} d_z$ 是 $k$ 的倍数。

下面我们来思考能否让这个条件是充分的，也就是满足条件即可构造出解。

首先我们将局面调整到一个简单的形式，也就是所有 $a_i < k$ 且不存在空出来的夹层，这个是简单的，给所有低于原先最高列的列不断加 $k$ 即可。

然后考虑怎么进行区间加 $1$ 操作后不要有空出来的夹层，你发现你只需要在区间加 $1$ 后给区间外所有低于这个区间的列不断加 $k$，就可以让区间加可能形成的夹层被消除，然后你可以再次仿照前面的方法将局面调整回简单形式。

但是你发现操作次数是 $O(n^3)$ 的，你发现每次做上一段描述的操作时花费了那么多操作次数却只调整了一个位置上的一个值，于是你考虑一个不行就多个，将一个位置上多个需要调整的值通过多次区间加调整，调整后再统一处理使得局面变回简单形式，就直接做到了 $O(n^2)$ 次操作次数，常数不是特别大，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 114;
int a[maxn],n,k;
int d[maxn];
vector< pair<int,int> > opt;
void maintain(){
    int mx=0;
    for(int i=1;i<=n;i++) mx=max(mx,a[i]);
    for(int i=1;i<=n;i++){
        while(a[i]<mx){
            opt.push_back(make_pair(1,i));
            a[i]+=k;
        }
    }
    int mi=1e9;
    for(int i=1;i<=n;i++) mi=min(mi,a[i]);
    for(int i=1;i<=n;i++) a[i]-=mi;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>a[i],d[i]=a[i]-a[i-1],d[i]=(d[i]+50*k)%k;
    //d[1] 和 d[n-k+1] 是没有限制的
    int v=0;
    for(int i=2;i<=k;i++){
        int sum=0;
        for(int j=i;j<=n;j+=k) sum=(sum+d[j])%k;
        if(i%k==(n+1)%k){
            v=sum;
            continue;
        }
        if(sum!=0){
            cout<<"-1\n";
            exit(0);
        }
    }
    maintain();
    v=(k-v)%k;
    for(int i=1;i<=v;i++){
        opt.push_back(make_pair(2,n-k+1));
        d[n-k+1]++;
        d[n-k+1]%=k;
        for(int j=n-k+1;j<=n;j++) a[j]++;
    }
    int h=0;
    for(int i=n-k+1;i<=n;i++) h=max(h,a[i]);
    for(int i=1;i<n-k+1;i++){
        while(a[i]<h){
            opt.push_back(make_pair(1,i));
            a[i]+=k;
        }
    }
    maintain();
    for(int i=n;i>k;i--){
        for(int j=1;j<=d[i];j++){
            opt.push_back(make_pair(2,i-k));
            d[i-k]++;
            d[i-k]%=k;
            for(int p=i-k;p<i;p++) a[p]++;
        }
        d[i]=0;
        int h=0;
        for(int p=i-k;p<i;p++) h=max(h,a[p]);
        for(int p=1;p<i-k;p++){
            while(a[p]<h){
                a[p]+=k;
                opt.push_back(make_pair(1,p));
            }
        }
        for(int p=i;p<=n;p++){
            while(a[p]<h){
                a[p]+=k;
                opt.push_back(make_pair(1,p));
            }
        }
        maintain();
    }
    cout<<opt.size()<<"\n";
    for(pair<int,int> now:opt) cout<<now.first<<" "<<now.second<<"\n";
    return 0;
}
```
