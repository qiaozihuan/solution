一个神秘的 $\log^2$ 做法。

首先考虑处理加减，先拆成 $\log V$ 个对一位的 $+1/-1$ 操作，然后维护 $v_i$ 表示当前第 $i$ 位加了多少，如果 $v_i$ 为 $2/-2$ 就往前进位，即 $v_{i+1}=v_{i+1}+\frac{v_i}{2},v_i=0$。

设计一个势能 $\phi$ 为 $v$ 中不为 $0$ 的个数，记每次操作的代价为 $c$，这会导致 $\phi$ 至少减 $c$，所以对 $v_i$ 的修改次数为 $n\log V$。

使用树状数组维护非 $0$ 位置，对于查询，设查询第 $i$ 位，且 $i$ 后面第一个 $v$ 非 $0$ 的位置为 $ps$。

- 如果 $v_i=0$，答案是否为 $1$ 取决于 $v_{ps}$ 是否为 $-1$。
- 否则，答案是否为 $1$ 取决于 $v_{ps}$ 是否不为 $-1$。

使用树状数组上二分求 $ps$，复杂度 $O(n\log n\log V)$，已经能过了。

优化就是发现每次修改都是对区间内的每一个数修改，即对 $l\le i\le r,v_i=a_i$，我们从底向上去更新树状数组，这应该能分析到单次修改 $O(len+\log n)$，总复杂度 $O(n\log V+n\log n)$。

这个做法应该也能压位优化，做到 $O(\dfrac{n\log n+n\log V}{w})$。

代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e7+100;
inline int lb(int x){return x&(-x);}
int v[N],LM;
struct bit{
    int T[N];
    void upd(int x,int v){
        for(int i=x;i<=LM;i+=lb(i)) T[i]+=v;
    }int qry(int x){
        int res=0;
        for(int i=x;i>0;i-=lb(i)) res+=T[i];
        return res;
    }int bin(int x){
        int ps=0,sum=0,qs=qry(x);
        for(int i=24;i>=0;i--){
            if(ps+(1<<i)>LM) continue;
            if(sum+T[ps+(1<<i)]<qs){
                ps+=(1<<i);
                sum+=T[ps];
            }
        }return ps+1;
    }
}b;
int n;
int Query(int x){
    int pos=b.bin(x-1);
    if(x==1) pos=0; 
    if(v[x]==0){
        return (v[pos]==-1);
    }else{
        return (v[pos]!=-1);
    }
}
void updpos(int x,int vl){
    int tvl=-(v[x]!=0);
    v[x]+=vl;
    if(abs(v[x])==2){
        updpos(x+1,v[x]/2);
        v[x]=0;
    }tvl+=(v[x]!=0);
    if(tvl) b.upd(x,tvl);
}
void Update(int a,int b){
    int sgn=1;if(a<0) sgn=-1,a=-a;
    for(int i=0;i<=30;i++){
        if((a>>i)&1) updpos(b+i,sgn);
    }
    //for(int i=1;i<=15;i++) cout<<v[i]<<' ';cout<<endl;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int o1,o2,o3;
    cin>>n>>o1>>o2>>o3;LM=n*30+50;
    for(int i=1;i<=n;i++){
        int op,a,b;
        cin>>op;
        if(op==1){
            cin>>a>>b;b++;
            Update(a,b);
        }else{
            cin>>a;a++;
            cout<<Query(a)<<'\n';
        }
    }cout.flush();
    return 0;
}
```
