# 题意
题目清晰，不再赘述。

# 做法
强制在线无法使用莫队，这启示我们直接思考一整个区间的答案。

设当前询问区间 $[L,R]$，区间内最小值的位置为 $p$。

首先左端点在 $[L,p]$，右端点在 $[p,R]$ 的所有区间，贡献都是 $a_p$，总共是 $a_p\times (p-l+1)\times (r-p+1)$。

然后考虑左端点在 $[L,p-1]$ 内的区间。

直接求一整个区间不好做，先考虑单点的贡献。设一个递推数组 $fl_i$，表示固定左端点为 $i$ 时，右端点为 $[i,n]$ 时的子序列的最小值之和，求法还是一直考虑区间内最小值，设 $suf_i$ 表示第 $i$ 个数，右边最近的小于等于他的数是第 $suf_i$ 个，转移如下：

$$f_i=(suf_i-i)\times a_{i} +f_{suf_i}$$

显然，这样算左区间的总贡献为 $fl_L-fl_p,fl_{L+1}-fl_p,\cdots fl_{p+1}-fl_p$。

很自然的想到后缀和优化，设 $gl_i=\sum_{j=i}^n fl_j$，则这个部分答案就是 $gl_L-gl_p-(p-l)fl_p$。

考虑右端点在 $[p+1,R]$ 内的区间，发现其实和上面的情况对称，于是没了。

总共时间复杂度 $O(n\log n +q)$，可以通过，完整代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
namespace gen{
	ull s,a,b,c,lastans=0;
	ull rand(){
		return s^=(a+b*lastans)%c;
	}
};
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
#define pt array<int,2>
const int N=1e5+10;
int n,Q,op,pre[N],suf[N],fl[N],gl[N],fr[N],gr[N],stk[N],top;ull ans=0;
pt st[20][N];
pt ask(int l,int r){
    int k=__lg(r-l+1);
    return min(st[k][l],st[k][r-(1<<k)+1]);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>Q>>op;
    F(i,1,n)cin>>st[0][i][0],st[0][i][1]=i;
    F(i,1,n){
        while(top&&st[0][stk[top]][0]>st[0][i][0])top--;
        pre[i]=(top?stk[top]:0),stk[++top]=i;
        fr[i]=fr[pre[i]]+(i-pre[i])*st[0][i][0];
        gr[i]=gr[i-1]+fr[i];
    }
    top=0;
    DF(i,n,1){
        while(top&&st[0][stk[top]][0]>st[0][i][0])top--;
        suf[i]=(top?stk[top]:n+1),stk[++top]=i;
        fl[i]=fl[suf[i]]+(suf[i]-i)*st[0][i][0];
        gl[i]=gl[i+1]+fl[i];
    }
    F(j,1,19)for(int i=1;i+(1<<j)-1<=n;i++)st[j][i]=min(st[j-1][i],st[j-1][i+(1<<(j-1))]);
    if(op==1)cin>>gen::s>>gen::a>>gen::b>>gen::c;
    F(i,1,Q){
        ull res=0,l,r;
        if(op==0){
            cin>>l>>r;
        }else{
            l=gen::rand()%n+1;
            r=gen::rand()%n+1;
            if(l>r) std::swap(l,r);
        }
        auto [v,p]=ask(l,r);
        res=v*(p-l+1)*(r-p+1);
        res+=gr[r]-gr[p]-fr[p]*(r-p)+gl[l]-gl[p]-fl[p]*(p-l);
        ans^=res,gen::lastans=res;
    }
    cout<<ans<<"\n";
    return 0;
}
```
