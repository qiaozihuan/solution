## 分析
显然我们可以把所有的字符分成若干个不交子集，使得这些子集内字符一定被规定相同。  
不同子集是否有必须不同的关系也是确定的，如果知道了这些，那么就可以 $\mathcal{O}(n)$ 求所有了。


具体而言就是按第一个字符位置的顺序遍历，每到一个子集，找到没有被前面必须不同的子集使用的最小字符使用即可。

那么我们要如何知道分组情况呢？

## $n\le 10^3$
暴力对每个回文确定字符关系。

确定不同关系只需考虑每个回文的左边右边不能一样即可，一共有 $\mathcal{O}(n)$ 个限制。

## 如何优化
我们胡一个结论。

我维护之前的回文串能到的最远的地方，然后之后的回文串从那个地方开始暴力加边。

实际上这是很对的。  
因为回文串就说明正反一样，那么假如我现在的回文串包含在之前能到的地方里的部分很显然在另一边找得到对应的，这里的限制一定与另一边的限制一样（因为保证合法）。

于是结束了，考虑最右端变化的次数，这显然是均摊 $\mathcal{O}(n)$ 的。

## Code

由于我代码可读性（大概）很强于是不加注释，不理解可以借助 AI。
```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#define ll long long
using namespace std;
ll n,fa[100005],ys[100005],zh,dc[100005]
,jc[100005],bj[100005],db[1005];
ll zbb(ll x){
    return (fa[x]==x)?x:fa[x]=zbb(fa[x]);
}
vector<ll>bc[100005];
int main(){
    scanf("%lld",&n);
    for(ll i=1;i<=n;i++){
        fa[i]=i;
        scanf("%lld",&dc[i]);
        dc[i]>>=1;
    }
    for(ll i=1;i<n;i++){
        scanf("%lld",&jc[i]);
        jc[i]>>=1;
    }
    for(ll i=1;i<=n;i++){
        if(zh<dc[i]+i){
            for(ll j=max(i,zh+1);j<=dc[i]+i;j++){
                ll qd=2*i-j,hd=j;
                ll qb=zbb(qd),hb=zbb(hd);
                if(qb!=hb){
                    if(qb>hb){
                        fa[qb]=hb;
                    }
                    else{
                        fa[hb]=qb;
                    }
                }
            }
            zh=max(zh,dc[i]+i-1);
        }
        if(i<n&&zh<i+jc[i]){
            for(ll j=max(i+1,zh+1);j<=i+jc[i];j++){
                ll qd=2*i-j+1,hd=j;
                ll qb=zbb(qd),hb=zbb(hd);
                if(qb!=hb){
                    if(qb>hb){
                        fa[qb]=hb;
                    }
                    else{
                        fa[hb]=qb;
                    }
                }
            }
            zh=max(zh,jc[i]+i-1);
        }
    }
    for(ll i=1;i<=n;i++){
        ll qd=i-dc[i]-1,hd=i+dc[i]+1;
        if(qd>=1&&hd<=n){
            ll qb=zbb(qd),hb=zbb(hd);
            if(qb<hb){
                bc[hb].push_back(qb);
            }
            else{
                bc[qb].push_back(hb);
            }
        }
        if(i<n){
            qd=i-jc[i],hd=i+jc[i]+1;
            if(qd>=1&&hd<=n){
                ll qb=zbb(qd),hb=zbb(hd);
                if(qb<hb){
                    bc[hb].push_back(qb);
                }
                else{
                    bc[qb].push_back(hb);
                }
            }
        }
    }
    for(ll i=1;i<=n;i++){
        ll ib=zbb(i);
        if(!bj[ib]){
            for(ll j='a';j<='z';j++){
                db[j]=0;
            }
            for(ll j:bc[ib]){
                db[bj[j]]=1;
            }
            for(ll j='a';j<='z';j++){
                if(!db[j]){
                    bj[ib]=j;
                    break;
                }
            }
        }
        printf("%c",bj[ib]);
    }
    return 0;
}
```
