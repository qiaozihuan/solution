倒着做，考虑删除矩形，不妨 $n \leqslant m$，有四种情况：

1. 如下左图，$n$ 是偶数时，可以删除大小为 $n \times \frac n 2$ 的矩形；
2. 如下中图，$2n < m$ 时，可以删除大小为 $n \times 2n$ 的矩形；
3. 如下右图，$2n > m$ 时，可以删除大小为 $\frac m 2 \times m$ 的矩形；
4. $2n = m$ 时可以删掉全部或者使用操作一递归处理。

![](https://cdn.luogu.com.cn/upload/image_hosting/kn5nff63.png)

考虑记忆化搜索，发生第三种情况会导致矩形大小至少减半，因此只会发生 $\log nm$ 次。但是当矩形长宽比很大时，操作一和操作二需要进行的次数很多，需要较快速的算法。

注意 $4n < m$ 时只能进行操作一或操作二，并且操作结束后仍满足 $2n < m$，合并这种情况。具体而言，设 $t = \lfloor \frac {m - 1} {2n} \rfloor$，进行 $t$ 次操作二后仍满足 $2n < m$。一次操作二可以换成四次操作一，因此令 $m \leftarrow m - 2tn$，最大区域数加上 $4t$，最小区域数加上 $t$。递归解决 $2n < m \leqslant 4n$ 的情况即可。

时间复杂度感觉上是不劣于 $O(n + m)$ 的。[据说](https://www.cnblogs.com/hhoppitree/p/18958698#tid-Jt3EbK)时间复杂度大约为 $O(\min(n, m)^{0.8})$。

实现时需要注意哈希表可能产生很多冲突导致效率下降，以下代码使用 `map` 进行记忆化。

```cpp
#include<iostream>
#include<map>

using namespace std;

struct node{
    int mx,mn;
    friend inline node operator+(const node &x,const node &y){
        return{max(x.mx,y.mx),min(x.mn,y.mn)};
    }
    inline node add()const{return{mx+1,mn+1};}
    inline node add(int _mx,int _mn)const{return{mx+_mx,mn+_mn};}
};

map<pair<int,int>,node>mp;
static inline node dfs(int n,int m){
    if(n>m)
        swap(n,m);
    if(n==1&&m==2)
        return{1,1};
    if(mp.find({n,m})!=mp.end())
        return mp[{n,m}];
    if(4*n<m){
        int t=(m-1)/(2*n);
        if(m-2*n*t<=2*n)
            --t;
        if(n&1)
            return mp[{n,m}]=dfs(n,m-2*n*t).add(t,t);
        return mp[{n,m}]=dfs(n,m-2*n*t).add(4*t,t);
    }else if(2*n<m){
        node ret=dfs(n,m-2*n).add();
        if(!(n&1))
            ret=ret+dfs(n,m-(n/2)).add();
        return mp[{n,m}]=ret;
    }else if(2*n==m){
        if(n&1)
            return{1,1};
        return mp[{n,m}]={dfs(n,m-(n/2)).mx+1,1};
    }else{
        if(!(n&1)&&!(m&1))
            return mp[{n,m}]=(dfs(n,m-(n/2))+dfs(n-(m/2),m)).add();
        else if(!(n&1))
            return mp[{n,m}]=dfs(n,m-(n/2)).add();
        else if(!(m&1))
            return mp[{n,m}]=dfs(n-(m/2),m).add();
        else
            return{0,0};
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    int n,m;
    cin>>n>>m;
    node ret=dfs(n,m);
    cout<<ret.mn<<' '<<ret.mx<<endl;
    return 0;
}
```
