感觉最近喜欢做板子题。

## 思路
首先我们考虑没有修改。

我们知道 Nim 游戏有个经典结论就是当前局面的石子数的异或和为 $0$ 时先手必输，而不为 $0$ 时先手必赢，因此只要在取走若干石子后异或和为 $0$。

我们考虑初始时是如下的式子：

$$
\bigoplus_{i=1}^{n} a_i
$$

然后假设我们从石堆 $1$ 中取走 $b$ 个石子：

$$
\bigoplus_{i=1}^{n} a_i \oplus a_1 \oplus (a_1-b)
$$

现在我们要使得这个式子的值 $=0$，也就是让 $a_1-b=\bigoplus_{i=2}^{n} a_i$，所以 $b=a_1 -\bigoplus_{i=2}^{n} a_i$，即 $b=a_1 - a_1 \oplus \bigoplus_{i=1}^{n} a_i$。

很显然我们有一个限制条件就是 $b > 0$，那么 $a_1 - a_1 \oplus \bigoplus_{i=1}^{n} a_i > 0$，即 $a_1 > a_1 \oplus \bigoplus_{i=1}^{n} a_i$。

根据异或的性质完全我们知道，只要在 $\bigoplus_{i=1}^{n} a_i$ 的最高位上 $a_i$ 也为 $1$，那么 $a_i \oplus \bigoplus_{i=1}^{n} a_i <a_i$ 一定成立。

所以我们只要求出区间的异或和以及区间每个二进制位上为 $1$ 的数有多少个就可以求出答案。

这时我们再看到问题的修改，发现是对区间上每一个位置上的值与修改给出的值取 $\max$，这很明显就是一颗吉司机线段树，所以我们在模板上进行修改就可以通过了。
## 代码
```
//by be_RISK uid:964876
namespace Rimuru{
    const int N=5e5+5;
    const int inf=4e18;
    int n,m;
    int a[N];
    namespace Seg{
        #define ls id<<1
        #define rs id<<1|1
        struct Tree{
            int sm,Mn,cMn,mn;
            int Madd;
            int cnt[31];
        }tr[N<<2];
        void push_up(int id){
            tr[id].sm=tr[ls].sm^tr[rs].sm;
            if(tr[ls].Mn==tr[rs].Mn){
                tr[id].Mn=tr[ls].Mn;
                tr[id].cMn=tr[ls].cMn+tr[rs].cMn;
                tr[id].mn=min(tr[ls].mn,tr[rs].mn);
            }else if(tr[ls].Mn<tr[rs].Mn){
                tr[id].Mn=tr[ls].Mn;
                tr[id].cMn=tr[ls].cMn;
                tr[id].mn=min(tr[ls].mn,tr[rs].Mn);
            }else{
                tr[id].Mn=tr[rs].Mn;
                tr[id].cMn=tr[rs].cMn;
                tr[id].mn=min(tr[rs].mn,tr[ls].Mn);
            }for(int i=0;i<=30;i++)
                tr[id].cnt[i]=tr[ls].cnt[i]+tr[rs].cnt[i];
        }
        void Add(int id,int Mn){
            if(tr[id].Mn>=Mn)return;
            if(tr[id].cMn&1)tr[id].sm^=tr[id].Mn^Mn;
            for(int i=0;i<=30;i++){
                if(tr[id].Mn>>i&1)tr[id].cnt[i]-=tr[id].cMn;
                if(Mn>>i&1)tr[id].cnt[i]+=tr[id].cMn;
            }
            tr[id].Mn=Mn;
            tr[id].Madd=Mn;
        }
        void push_down(int id,int l,int r){
            if(tr[id].Madd==-1)
            return ;
            Add(ls,tr[id].Madd);
            Add(rs,tr[id].Madd);
        }
        void build(int id,int l,int r){
            if(l==r){
                tr[id].cMn=1;
                tr[id].Mn=tr[id].sm=a[l];
                tr[id].mn=inf;
                for(int i=30;~i;--i)tr[id].cnt[i]=(bool)(a[l]>>i&1);
                return ;
            }int mid=l+r>>1;
            build(ls,l,mid);
            build(rs,mid+1,r);
            push_up(id);
        }
        void umn(int id,int l,int r,int s,int t,int v){
            if(tr[id].Mn>=v)return ;
            if(s<=l&&r<=t&&tr[id].mn>v){
                Add(id,v);
                return;
            }push_down(id,l,r);
            int mid=l+r>>1;
            if(s<=mid)umn(ls,l,mid,s,t,v);
            if(mid<t) umn(rs,mid+1,r,s,t,v);
            push_up(id);
        }
        int querysm(int id,int l,int r,int s,int t){
            if(s<=l&&r<=t)return tr[id].sm;
            push_down(id,l,r);
            int mid=l+r>>1,ret=0;
            if(s<=mid)ret^=querysm(ls,l,mid,s,t);
            if(mid<t) ret^=querysm(rs,mid+1,r,s,t);
            return ret;
        }
        int querycn(int id,int l,int r,int s,int t,int p){
            if(s<=l&&r<=t)return tr[id].cnt[p];
            push_down(id,l,r);
            int mid=l+r>>1,ret=0;
            if(s<=mid)ret+=querycn(ls,l,mid,s,t,p);
            if(mid<t) ret+=querycn(rs,mid+1,r,s,t,p);
            return ret;
        }
    }using namespace Seg;
    void Main(int T=0){
        n=read(),m=read();
        for(int i=1;i<=n;i++)a[i]=read();
        build(1,1,n);
        while(m--){
            int op=read(),l=read(),r=read(),x=read();
            if(op==1)umn(1,1,n,l,r,x);
            else{
                int sum=querysm(1,1,n,l,r)^x;
                if(!sum)puts("0");
                else{
                    for(int i=30;~i;--i){
                        if(sum>>i&1){
                            write(querycn(1,1,n,l,r,i)+(x>>i&1),1);
                            break;
                        }
                    }
                }
            }
        }
    }
    void dio(int T=1){
        for(int i=1;i<=T;i++)Main();
    }
}
```
