模拟赛搬了，出题人改成 $x\le18$，然后我认为原做法过不了，于是写了一个更快的，在本题中卡到 200ms 左右。

$f_{i,S}$ 表示第 $i$ 层选了 $S$ 中的点的方案数。转移就是枚举上一层选什么，把不冲突的加起来。

可以矩阵优化。

我们不关心在一层中已经非法的状态，可以直接省去。

注意到如果一层旋转、翻转，是不会对下一层的方案数产生影响的，因为可以下一层跟着转。

于是如果两个状态经过旋转或翻转后重合，就合并它们。

此时只剩最多 $133$ 个状态，可以通过。

复杂度：$O(s^3\log n)$，其中 $s$ 为状态数。

code：

```cpp
#include <bits/stdc++.h>
#define int unsigned long long
void read(int &x){x=0;char c=getchar();for(;!isdigit(c);c=getchar());for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);}
#define read2(a,b) read(a),read(b)
#define read3(a,b,c) read2(a,b),read(c)
#define read4(a,b,c,d) read3(a,b,c),read(d)
using namespace std;
constexpr int mod=998244353;
int tot;
struct matrix{
    int v[133][133];
    int &operator()(int x,int y){
        return v[x][y];
    }
    matrix operator*(matrix x){
        matrix res;
        for(int i=0;i<tot;i++){
            for(int j=0;j<tot;j++){
                res(i,j)=0;
            }
        }
        for(int i=0;i<tot;i++){
            for(int j=0;j<tot;j++){
                for(int k=0;k<tot;k++){
                    res(i,j)+=v[i][k]*x(k,j)%mod;
                }
            }
        }
        for(int i=0;i<tot;i++){
            for(int j=0;j<tot;j++){
                res(i,j)%=mod;
            }
        }
        return res;
    }
    constexpr matrix e(){
        matrix res={};
        for(int i=0;i<133;i++)
            for(int j=0;i<133;i++)
                res.v[i][j]=0;
        for(int i=0;i<133;i++)
            res.v[i][i]=1;
        return res;
    }
};
constexpr matrix e=matrix().e();
matrix qp(matrix x,int y){
    matrix res=e;
    while(y){
        if(y&1)res=res*x;
        x=x*x;
        y>>=1;
    }
    return res;
}
matrix ans,tr;
int n,k;
vector<int>valid;
bool rev(int S,int T){
    for(int i=0;i<k;i++){
        if((S>>i&1)!=(T>>k-i-1&1))return 0;
    }
    return 1;
}
bool chk(int S,int T){
    for(int i=0;i<k;i++){
        S=(S>>1)|((S&1)<<k-1);
        if(S==T)
            return 1;
        if(rev(S,T))
            return 1;
    }
    return 0;
}
flat_set<int>cnt[131072];
bool chk(int S){
    for(int i=1;i<k;i++)
        if((S>>i&1)&&(S>>i-1&1))
            return 0;
    if((S&1)&&(S>>k-1&1))return 0;
    for(int x:valid)
        if(chk(S,x)){
            cnt[x].insert(S);
            return 0;
        }
    return 1;
}
int calc(int S,int T){
    int res=0;
    for(int y:cnt[T]){
        if(!(S&y))res++;
    }
    return res;
}
void slv(){
    read2(n,k);
    for(int i=0;i<(1<<k);i++){
        if(chk(i))valid.push_back(i);
    }
    tot=valid.size();
    for(int i=0;i<tot;i++){
        cnt[valid[i]].insert(valid[i]);
        ans(0,i)=cnt[valid[i]].size();
    }
    for(int i=0;i<tot;i++){
        for(int j=0;j<tot;j++){
            tr(i,j)=calc(valid[i],valid[j]);
        }
    }
    tr= qp(tr,n-1);
    ans=ans*tr;
    int res=0;
    for(int i=0;i<tot;i++)res+=ans(0,i);
    res%=mod;
    cout<<res<<endl;
}
signed main(){
    slv();
    return 0;
}
```
