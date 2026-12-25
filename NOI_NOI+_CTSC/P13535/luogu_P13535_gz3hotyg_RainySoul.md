感觉是个好题哦。

不难发现就算一次操作只买一个的函数调用次数是 $\frac{(0+99)\times 100}{2}=4950$，所以 $5000$ 的操作次数限制是假的。可以尝试通过某些操作将整个 $P$ 序列求出来之后从小到大补齐。

一次询问相当于查出来一个方程 $P_{a_1}+P_{a_2}+\cdots +P_{a_k} = sum$。首先考虑一次查询怎么查一定不会似，需要保证查询值 $P_{a_k}\le X<P_{a_1}$，稳妥的取法是直接取 $X=\lfloor\frac{sum}{x}\rfloor$。不过注意当一个方程是 $P_{a_1}=sum$ 的时候要查 $sum-1$。

每次查询得到的 $a_1$ 相比于上次的必定后移，于是我们重复上面操作可以得到 $P_{n-1}$。然后很自然地想能否从后往前一个一个还原。现在假设我们求得 $P_{n-1}$，考虑如何还原 $P_{n-2}$。首先肯定是将 $P_{n-1}$ 带入到已知方程里面暴力消元，如果我们有一个以 $P_{n-2}$ 为开头的方程那么就可以求得 $P_{n-2}$，如果没有的话就从现在所有方程里面找出来 $a_1$ 最大的那个，由我们之前的操作方法每次操作 $a_1$ 必定后移，可以将这个序列不断操作直到这个 $a_1$ 为 $n-2$，然后求得了 $P_{n-2}$。仿照 $P_{n-2}$ 的方式可以得到 $P_{n-3}$，然后一路推到 $P_{1}$。

考虑这样操作的合法性，每个位置只会被作为一个方程的开头，这样即使在最坏情况下也满足 $P_i$ 被购买次数 $\le i$。

AC code：

```cpp
#include <utility>
#include <vector>
using namespace std;
const int N=110;
std::pair<std::vector<int>, long long> transaction(long long M);
long long p[N],cnt[N];
struct zyx{
    vector<int> a;
    long long sum=0,vis=0;
};
vector<zyx> v;
void solve(int n){
    for(int i=n-1;i>=1;i--)
        while(cnt[i]<i)transaction(p[i]),cnt[i]++;
    return;
}
void buy_souvenirs(int n,long long P0){
    p[0]=P0;
    auto temp=transaction(p[0]-1);
    for(int i=0;i<(int)temp.first.size();i++)cnt[temp.first[i]]++;
    v.push_back((zyx){temp.first,p[0]-1-temp.second,0});
    for(int i=n-1;i>0;i--){
        if(p[i])continue;
        while(1){
            int flag=0;
            for(int j=0;j<(int)v.size();j++){
                for(int k=v[j].a.size()-1;k>=0;k--){
                    if(p[v[j].a[k]])v[j].vis=0,v[j].sum-=p[v[j].a[k]],v[j].a.pop_back();
                    else break;
                }
            }
            for(int j=0;j<(int)v.size();j++){
                if(v[j].sum==0)continue;
                if(v[j].a[0]==i){
                    p[i]=v[j].sum,flag=1,v[j].vis=1;
                    break;
                }
            } 
            if(flag==1)break;
            for(int j=v.size()-1;j>=0;j--){
                if(v[j].a.size()==0||v[j].sum==0||v[j].vis==1)continue;
                if(v[j].a.size()==1){
                    p[v[j].a[0]]=v[j].sum;
                    auto temp=transaction(v[j].sum-1);
                    long long SUM=v[j].sum-1-temp.second;
                    for(int k=0;k<(int)temp.first.size();k++)cnt[temp.first[k]]++;
                    for(int k=(int)temp.first.size()-1;k>=0;k--){
                        int now=temp.first[k];
                        if(p[now]){
                            SUM-=p[now];
                            temp.first.pop_back();
                        }
                        else break;
                    }
                    v.push_back((zyx){temp.first,SUM,0}),v[j].sum=0,v[j].a.pop_back();
                    break;
                }
                auto temp=transaction(v[j].sum/(int)v[j].a.size());
                long long SUM=v[j].sum/(int)v[j].a.size()-temp.second;
                for(int k=0;k<(int)temp.first.size();k++)cnt[temp.first[k]]++;
                for(int k=(int)temp.first.size()-1;k>=0;k--){
                    int now=temp.first[k];
                    if(p[now]){
                        SUM-=p[now];
                        temp.first.pop_back();
                    }
                    else break;
                }
                v[j].vis=1,v.push_back((zyx){temp.first,SUM,0});
                break;
            }
        }
    }
    solve(n);
}
```

你是不是以为主播没有每次把 $a_1$ 最大的方程拎出来操作？其实直接从后往前扫可以保证所有方程的 $a_1$ 是单调递增的。

莫名其妙地在速度上遥遥领先拿下最优解。
