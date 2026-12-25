显然题目的要求是，让我们构造至少 $N^*$ 个值域 $[0,M)$ 的三元组，使得任意一对数至多在一个三元组内出现。

或者从图论的角度看，就是给定 $M$ 个点的完全图（每个点额外连一条自环），你需要选出至少 $N^*$ 个边不交的三元环。

这样，我们只要记录每条边对应的三元环编号即可解决问题：A 发对应编号的三元环，B 收到边对应三元环的编号。

---

第一种构造非常简单：直接构造所有满足 $i+j+k\equiv 0\pmod M$ 的无序三元组 $(i,j,k)$ 即可。显然这是合法的，因为知道其中任意两个数，第三个数就确定了。

这样构造出来的三元组数量恰好是题目中给出的 $N^*$。

---

我们还有更优的第二种构造。第二种构造需要 [Steiner 三元系](https://www.luogu.com.cn/article/1vvf4wal)。

可以发现我们不会传 $(a,a,b)$，这样显然是不如传 $(a,a,a)$ 的，后者还多了一个 $(a,b)$ 可以用。那么我们先把形如 $(i,i,i)$ 的 $M$ 个三元组拿出来，接下来的三元组中三个数互不相同。

但是题目中的 $M$ 是偶数，此时 Steiner 三元系并不存在。当 $M\not\equiv 4\pmod 6$ 时，我们可以构造大小为 $M+1$ 的 Steiner 三元系，然后把包含 $M+1$ 的三元组删去，即可得到 $N=\frac 56M+\frac 13\binom M2$ 的构造，优于题目中给出的 $N^*$。否则我们直接构造大小为 $M-1$ 的 Steiner 三元系，即可得到 $N=\frac 23(M+1)+\frac13\binom M2$ 的构造。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <bitset>
#include <string>
#include <random>
#include <ctime>
#include <tuple>
#include <array>

#define rgall(arr)          (arr).begin(),(arr).end()
#define rgo1(arr,cnt)       (arr).begin()+1,(arr).begin()+1+(cnt)
#define rgcnt(arr,cnt)      (arr).begin(),(arr).begin()+(cnt)
#define rgany(arr,rgl,rgr)  (arr).begin()+(rgl),(arr).begin()+(rgr)
#define fori(i,a,b)         for(int i=(a);i<=(b);i++)
#define ford(i,a,b)         for(int i=(a);i>=(b);i--)
#define fori0(i,a,b)        for(int i=(a);i<(b);i++)
#define ford0(i,a,b)        for(int i=(a);i>(b);i--)
#define fr first
#define sc second

using namespace std;

array<array<int,3>,3100000> ansa;
array<array<int,4400>,4400> ansb,va;

void quasi_group(int n)
{
    fori0(i,0,n)
        fori0(j,0,n)
            va[j][(i+i-(i+i>=n)*(n-!(n%2))+n-j)%n]=i;
}
int setup(int n)
{
    int m=(n+1)/3,res=0;
    quasi_group(m);
    auto f=[n,m](int i,int j){return i+m*j;};
    auto g=[n,&res](int a,int b,int c)
    {
        if(a>=n||b>=n||c>=n)
            return;
        ansa[res++]={a,b,c};
    };
    fori0(i,0,n)
        g(i,i,i);
    fori0(i,0,m&1?m:m>>1)
        g(f(i,0),f(i,1),f(i,2));
    fori(k,0,2)
        fori0(i,0,m)
            fori0(j,i+1,m)
                g(f(i,k),f(j,k),f(va[i][j],(k+1)%3));
    // if(n%6==2)
    //     fori(j,0,2)
    //         fori0(i,0,m>>1)
    //             g(n-2,f(i,j),f((m>>1)+i,(j+2)%3));
    fori0(i,0,res)
        fori(j,0,2)
            fori(k,0,2)
                if(j!=k)
                    ansb[ansa[i][j]][ansa[i][k]]=i;
    return res;
}
vector<int> encode(int a)
{
    return vector<int>(rgall(ansa[a]));
}
int decode(int a,int b)
{
    return ansb[a][b];
}

// int main(int argc,char* argv[],char* envp[])
// {
//     ios::sync_with_stdio(false);
//     cin.tie(nullptr);
//     int n,ans;
//     cin>>n>>ans>>argc;
//     int maxv=setup(n);
//     if(maxv<ans)
//         return cerr<<"WA:"<<maxv<<'<'<<ans<<'\n',0;
//     cout<<"AC:"<<maxv<<">="<<ans<<endl;
//     default_random_engine rdeg(time(nullptr));
//     uniform_int_distribution<int> rd(0,maxv-1);
//     while(argc--)
//     {
//         int a=rd(rdeg);
//         auto b=encode(a);
//         shuffle(rgall(b),rdeg);
//         if(decode(b[0],b[1])!=a)
//             return cerr<<"WA:"<<decode(b[0],b[1])<<"!="<<a<<endl,0;
//     }
//     return 0;
// }
```
