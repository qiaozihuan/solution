题意：给你一个长为 $n$ 的序列 $a$，你可以进行至多 $3n+1$ 次询问，每次询问形如 $(l,r)$，表示将区间 $[l,r]$ 的所有元素乘上 $-1$（该操作永久生效），然后你会得到一个数表示当前 $a$ 序列的可以为空的最大子段和。求出序列 $a$。

首先记 $mx$ 为 $a$ 的最大子段和，那么显然有 $mx\ge 0$。

假如 $\forall 1\le i\le n,a_i\ge 0$，那么我们可以通过反转 $[1,i]$ 和反转 $[1,i-1]$ 的结果作差得到 $a_i$，所以我们现在变成了 $2n+2$ 次操作使得：$\forall1\le i\le n,a_i\gets |a_i|$ 并知道 $a_i$ 的正负性。

如果 $mx=0$，说明当前序列中不存在正数，直接全局反转一次进行上述操作就结束了。

我们再刻画一下最大子段和 $mx$，记 $[l,r]$ 满足 $\sum\limits_{i=l}^r a_i=mx$，那么有：$a_l,a_r>0,\max\limits_{i=1} ^{l-1} \sum\limits_{j=1}^i a_i\le 0,\max\limits_{i=r+1} ^{n} \sum\limits_{j=i}^n a_i\le 0$。

我们单独反转每一个数（这里指全局只有这一个数是反转的） $i$，若操作之后 $mx$ 增加，则结束枚举，记这个位置为 $p$。

那么 $p$ 满足：$a_p<0,\forall 1\le l \le r\le n\land \sum\limits_{i=l}^r a_i=mx,l\le p\le r$。这个不难理解，你反转了它，使得 $mx$ 增加，那么它本身肯定也增加了；由于改完它之后 $mx$ 增加了，那不包含 $p$ 的子段和一定小于 $mx$。如果不存在这样的一个 $p$，那么说明所有元素均非负，这是上面的子问题。求 $p$ 的次数是 $n$，只需要在每次反转时把上一个数反转回去即可。

现在求出 $p$ 后，我们依次向两边拓展，如果反转一个位置 $i$ 后 $mx$ 不降，显然 $a_i\le0$，否则 $a_i>0$。因为我已经让 $i$ 到 $p$ 之间的数均非负了，那么这之间的数一定会贡献到 $mx$ 里，与 $p$ 的证明类似，所以 $i$ 的修改就足以决定 $mx$ 的变化。

这个过程操作数上界是 $n-1+2=n+1$（ $2$ 是左右两个边界反转回来的操作数，其他位置反转回来跟求 $p$ 时的优化方式相同）的。

现在算总次数：一开始求 $mx$ 需要两次，一共就是：$2+n+n+1=2n+3$，当且仅当求 $p$ 和求绝对值都满了才会超 $1$，但我们分析上界：$p$ 求满需要满足 $p=n$，但这样求绝对值时右边的 $1$ 就能省掉，所以上界取不到，于是做完了。

代码：


```cpp
#include<bits/stdc++.h>
#define F(a,b) for(int i=(a);i<=(b);i++)
#define R(a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=1005;
int T,n,a[N],tag[N],q0,q1,p,y,val,re;
int IO(int l,int r,int a=0){cout<<"? "<<l<<' '<<r<<endl;if(!a)F(l,r) tag[i]=-tag[i];cin>>l;return l;}
void print(){cout<<"! ";F(1,n) cout<<a[i]*tag[i]<<' ';cout<<endl;}
void C(int x){F(1,n-1) y=IO(i,i,1),a[i]=x-y,x=y;a[n]=x;print();}
void solve(){
    F(1,n) tag[i]=1;q0=IO(1,n),val=q1=IO(1,n),p=re=0;
    if(!q0||!q1){if(!q1) IO(1,n);return C(max(q0,q1));}
    F(1,n){y=IO(max(i-1,1),i),p=y>val?(val=y,i):p;if(p) break;}
    R(p-1,1) y=IO(i,i+re),val=y>=val?(re=0,y):(re=1,val);
    if(re) val=IO(1,1);re=0;
    F(p+1,n) y=IO(i-re,i),val=y>=val?(re=0,y):(re=1,val);
    if(re) val=IO(n,n);C(val);
}
int main(){
    cin>>T;
    while(T--) cin>>n,solve();
    return 0;
}
```
