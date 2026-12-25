# 题意

给定字符串 $S$ 和 $T$，求把 $T$ 最少划分成多少个连续子串，使得每个子串都是 $S$ 的子串。

# 分析

考虑贪心，每次从 $i$ 出发，找到最大的 $j$ 使得 $T[i \dots j]$ 是 $S$ 的子串，将其作为一段，然后从 $j+1$ 重新开始。

::::info[证明]

设贪心产生的断点为 $g_1 < g_2 < \cdots < g_{k'} = M$（共 $k'$ 段），任意合法划分的断点为 $p_1 < p_2 < \cdots < p_k = M$（共 $k$ 段）。

**引理：**

> 对所有 $1 \le i \le \min(k, k')$，均有 $g_i \ge p_i$。

**数学归纳法证明：**

基础情况（$i=1$）：

$g_1$ 是满足 $T[1\dots g_1] \subseteq S$ 的最大位置。由于合法划分中 $T[1\dots p_1]$ 是 $S$ 的子串，由 $g_1$ 的最大性知 $g_1 \ge p_1$。

归纳步骤：

假设 $g_i \ge p_i$ 成立。在合法划分中，$T[p_i+1 \dots p_{i+1}]$ 是 $S$ 的子串。

由于 $g_i \ge p_i$，有 $g_i + 1 \ge p_i + 1$，因此：

$$T[g_i+1 \dots p_{i+1}] \subseteq T[p_i+1 \dots p_{i+1}] \subseteq S$$

贪心策略从 $g_i+1$ 开始匹配，由于 $T[g_i+1 \dots p_{i+1}]$ 已经是 $S$ 的合法子串，它至少能匹配到 $p_{i+1}$，故：

$$g_{i+1} \ge p_{i+1}$$

归纳完成。

**反证法：**

若 $k' > k$，由引理得 $g_k \ge p_k = M$，即 $g_k = M$，说明贪心在第 $k$ 步或之前已结束，与 $k' > k$ 矛盾。

因此 $k' \le k$，所以贪心策略的段数不超过任何合法方案，即贪心最优。

::::

# 实现

最长匹配考虑用 SAM，在失配时计数。因为第一段也需要剪一刀，所以最终答案为失配次数加一。
::::info[如果你学会就补药打开]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ccf ((1+1)>>1<<1)
namespace F_____
{
    char buf[1<<21],*p1=buf,*p2=buf;
    inline int g____(void)
    {
        return p1==p2&&(p2=(p1=buf)+
                fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
    }
    inline int r___()
    {
        int x=0,f=1,ch=g____();
        while(!isdigit(ch))
        {
            if(ch=='-')f=-f;
            ch=g____();
        }
        while(isdigit(ch))
        {
            x=x*10+ch- '0';
            ch=g____();
        }
        return x*f;
    }
    inline char r_______()
    {
        char ch=g____();
        while(!isalpha(ch))ch=g____();
        return ch;
    }
    char buf2[1<<21],buf3[25];
    int tp_l,buf2_l=-1;
    inline void f____(void)
    {
        fwrite(buf2,1,buf2_l+1,stdout),buf2_l=-1;
    }
    template<typename T>
    inline void p_____(T x,char ch=10)
    {
        if(buf2_l>(1<<20))f____();
        if(x<0)buf2[++buf2_l]='-',x=-x;
        do buf3[++tp_l]=x%10+48;
        while(x/=10);
        do buf2[++buf2_l]=buf3[tp_l];
        while(--tp_l);
        buf2[++buf2_l]=ch;
    }
    struct auto_flush
    {
        ~auto_flush(){f____();}
    }auto_flush_tool;
}
using namespace F_____;
constexpr int mod=998244353;
constexpr int G=3;
constexpr int Gi=332748118;
constexpr int inv2=(mod+1)/2;
static int qpow(int a,int b)
{
    int res=1;
    while(b)
    {
        if(b&1)res=1ll*res*a%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return res;
}
void ntt(vector<int>& f,bool inv)
{
    int n=f.size();
    for(int i=0,j=0;i<n;++i)
    {
        if(i<j)swap(f[i],f[j]);
        int k=n>>1;
        for(;j&k;k>>=1)j^=k;
        j^=k;
    }
    for(int mid=1;mid<n;mid<<=1)
    {
        int wn=qpow(inv?Gi:G,(mod-1)/(mid<<1));
        for(int i=0;i<n;i+=mid<<1)
        {
            int w=1;
            for(int j=0;j<mid;++j,w=1ll*w*wn%mod)
            {
                int x=f[i+j];
                int y=1ll*f[i+j+mid]*w%mod;
                f[i+j]=(x+y)%mod;
                f[i+j+mid]=(x-y+mod)%mod;
            }
        }
    }
    if(inv)
    {
        int invn=qpow(n,mod-2);
        for(int& v:f)v=1ll*v*invn%mod;
    }
}
struct ________________________
{
    vector<int> num;
    ________________________():num({0}){}
    ________________________(int x)
    {
        if(x==0)
        {
            num={0};
            return;
        }
        while(x)
        {
            num.emplace_back(x%10);
            x/=10;
        }
    }
    size_t size()const
    {
        return num.size();
    }
    int  operator[](int idx)const{return num[idx];}
    int& operator[](int idx){return num[idx];}
    int cmp(const ________________________& x)const
    {
        if(num.size()<x.num.size())return -1;
        if(num.size()>x.num.size())return  1;
        int l=num.size()-1;
        for(int i=l;i>=0;--i)
        {
            if(num[i]<x[i])return -1;
            if(num[i]>x[i])return  1;
        }
        return 0;
    }
    bool operator< (const ________________________& x)const{return cmp(x)==-1;}
    bool operator> (const ________________________& x)const{return cmp(x)== 1;}
    bool operator==(const ________________________& x)const{return cmp(x)== 0;}
    bool operator!=(const ________________________& x)const{return cmp(x)!= 0;}
    bool operator<=(const ________________________& x)const{return cmp(x)!= 1;}
    bool operator>=(const ________________________& x)const{return cmp(x)!=-1;}
    ________________________ add(const ________________________& x)const
    {
        int n=num.size(),m=x.num.size();
        int len=max(n,m)+1;
        ________________________ res;
        res.num.assign(len,0);
        int carry=0;
        for(int i=0;i<len;++i)
        {
            int a=i<n?num[i]:0;
            int b=i<m?x[i]:0;
            int val=a+b+carry;
            res[i]=val%10;
            carry=val/10;
        }
        while(res.num.size()>1&&res.num.back()==0)
            res.num.pop_back();
        return res;
    }
    ________________________ sub(const ________________________& x)const
    {
        assert(*this>=x);
        int n=num.size(),m=x.num.size();
        ________________________ res;
        res.num.assign(n,0);
        int borrow=0;
        for(int i=0;i<n;++i)
        {
            int b=i<m?x[i]:0;
            int val=num[i]-b-borrow;
            if(val<0)
            {
                val+=10;
                borrow=1;
            }
            else borrow=0;
            res[i]=val;
        }
        while(res.num.size()>1&&res.num.back()==0)
            res.num.pop_back();
        return res;
    }
    ________________________ mul_int(int x)const
    {
        if(x==0)return ________________________(0);
        ________________________ res;
        res.num.clear();
        int carry=0;
        for(int i=0;i<num.size()||carry;++i)
        {
            int val=carry;
            if(i<num.size())val+=1LL*num[i]*x;
            res.num.emplace_back(val%10);
            carry=val/10;
        }
        return res;
    }
    ________________________ mul(const ________________________& x)const
    {
        int n=num.size(),m=x.num.size();
        int len=1;
        while(len<n+m)len<<=1;
        vector<int> a(len),b(len);
        for(int i=0;i<n;++i)a[i]=num[i];
        for(int i=0;i<m;++i)b[i]=x[i];
        ntt(a,0);
        ntt(b,0);
        for(int i=0;i<len;++i)a[i]*=b[i];
        ntt(a,1);
        ________________________ res;
        res.num.clear();
        int carry=0;
        for(int i=0;i<len||carry;++i)
        {
            int val=llroundl(a[i])+carry;
            res.num.emplace_back(val%10);
            carry=val/10;
        }
        while(res.num.size()>1&&res.num.back()==0)
            res.num.pop_back();
        return res;
    }
    ________________________ operator>>(int k)const
    {
        if(k>=(int)num.size())return ________________________(0);
        ________________________ res;
        res.num.assign(num.begin()+k,num.end());
        while(res.num.size()>1&&res.num.back()==0)
            res.num.pop_back();
        return res;
    }
    auto div_int(int x)const->pair<________________________,int>
    {
        ________________________ res;
        res.num.resize(num.size());
        int r=0;
        for(int i=num.size()-1;i>=0;--i)
        {
            r=r*10+num[i];
            res[i]=r/x;
            r%=x;
        }
        while(res.num.size()>1&&res.num.back()==0)
            res.num.pop_back();
        return {res,(int)r};
    }
    auto div(const ________________________& b)const->pair<________________________,________________________>
    {
        const ________________________& a=*this;
        if(a<b)return {________________________(0),a};
        if(b==________________________(1))return {a,________________________(0)};
        int len_a=a.num.size();
        int len_b=b.num.size();
        int k=len_a;
        ________________________ n2;
        n2.num.assign(k+1,0);
        n2[k]=2;
        int init_k=k-len_b;
        ________________________ X;
        X.num.assign(init_k+1,0);
        X[init_k]=1;
        for(int idx=0;idx<15;++idx)
        {
            ________________________ bX=b*X;
            ________________________ tmp=n2-bX;
            ________________________ X_temp=X*tmp;
            ________________________ nxt=X_temp>>k;
            if(nxt==X)break;
            X=nxt;
        }
        ________________________ aX=a.mul(X);
        ________________________ q0=aX>>k;
        ________________________ q=q0;
        ________________________ prod=q*b;
        while(prod>a&&q>________________________(0))
        {
            q=q-________________________(1);
            prod=prod-b;
        }
        while(true)
        {
            ________________________ new_prod=prod+b;
            if(new_prod>a) break;
            q=q+________________________(1);
            prod=new_prod;
        }

        ________________________ r=a-prod;
        return {q,r};
    }
    ________________________  operator+(const ________________________& x)const{return add(x);}
    ________________________  operator-(const ________________________& x)const{return sub(x);}
    ________________________  operator*(const ________________________& x)const{return mul(x);}
    ________________________  operator/(const ________________________& x)const{return div(x).first;}
    ________________________  operator%(const ________________________& x)const{return div(x).second;}
    ________________________  operator*(const int& x)const{return mul_int(x);}
    ________________________  operator/(const int& x)const{return div_int(x).first;}
    ________________________  operator%(const int& x)const{return div_int(x).second;}
    ________________________  operator^(int k)const
    {
        ________________________ res(1);
        ________________________ base=*this;
        while(k>0)
        {
            if(k&1)res=res*base;
            base=base*base;
            k>>=1;
        }
        return res;
    }
    ________________________& operator+=(const ________________________& x){*this=*this+x;return*this;}
    ________________________& operator-=(const ________________________& x){*this=*this-x;return*this;}
    ________________________& operator*=(const ________________________& x){*this=*this*x;return*this;}
    ________________________& operator/=(const ________________________& x){*this=*this/x;return*this;}
    ________________________& operator%=(const ________________________& x){*this=*this%x;return*this;}
    ________________________  operator*=(const int& x){*this=*this*x;return*this;}
    ________________________  operator/=(const int& x){*this=*this/x;return*this;}
    ________________________  operator%=(const int& x){*this=*this%x;return*this;}
    friend istream& operator>>(istream& in,________________________& x)
    {
        string s;
        in>>s;
        int len=s.size();
        x.num.assign(len,0);
        for(int i=0;i<len;++i)x[i]=s[len-i-1]^'0';
        return in;
    }
    friend ostream& operator<<(ostream& out,const ________________________& x)
    {
        int n=x.num.size();
        for(int i=n-1;i>=0;--i)out<<x[i];
        return out;
    }
};
constexpr int maxm=25e4+10;
constexpr int INF=1e18;
constexpr double eps=1e-8;
constexpr int K=128;
int _,__,___,____,_____,______,_______,________=1,_________=1,__________[500010][26],___________[500010],____________[500010],_____________[500010];
char ______________;
void s______(int _______________)
{
    int ________________=________;
    ________=++_________;
    ____________[________]=____________[________________]+1,_____________[________]=1;
    for(;________________&&!__________[________________][_______________];________________=___________[________________])__________[________________][_______________]=________;
    if(!________________)___________[________]=1;
    else
    {
        int _________________=__________[________________][_______________];
        if(____________[_________________]==____________[________________]+1)___________[________]=_________________;
        else
        {
            int __________________=++_________;
            ____________[__________________]=____________[________________]+1;
            ___________[__________________]=___________[_________________];
            ___________[_________________]=__________________;
            ___________[________]=__________________;
            memcpy(__________[__________________],__________[_________________],sizeof(__________[_________________]));
            for(;________________&&__________[________________][_______________]==_________________;________________=___________[________________])__________[________________][_______________]=__________________;
        }
    }
}
signed main()
{
    _=r___(),__=r___();
    for(int _____________________=1;_____________________<=_;++_____________________)
    {
        ______________=r_______();
        s______(______________-'A');
    }
    int ___________________=1;
    for(int _____________________=1;_____________________<=__;++_____________________)
    {
        ______________=r_______();
        int ____________________=______________-'A';
        if(!__________[___________________][____________________])
        {
            ++_____;
            ___________________=1;
        }
        ___________________=__________[___________________][____________________];
    }
    p_____(_____+1);
    return ccf;
}
```
::::
