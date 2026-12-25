场切了非常开心。

拼接看上去不是很好算，考虑枚举位数，容易发现位数确定了这玩意是个多项式。

然后发现这个东西很能 DP。设 $f_{i,j,0/1/2}$ 为考虑到第 $i$ 个数的 $j$ 次项系数，上一个问号用了乘号/最后一个拿了的 $x$ 在上一个乘法后面/前面，然后用一个 $g_{i,j,0/1/2}$ 表示不考虑上一个乘号后面的东西的值方便转移。转移方程我写了一大坨，可以参考代码。

然后就可以拉格朗日插值做了。时间复杂度 $O(n^2 \log V)$。

```cpp
namespace KnownError_{
    constexpr int N = 2005, mod = 1e9+7;
    using mint = modint<mod>;
    mint lagrange(const vector<mint> &ve,mint k){
        int n=sizc(ve)-1;
        vector<mint> fac(n+1),invf(n+1),pre(n+1),suf(n+1);
        fac[0]=1;pre[0]=k;
        rep(i,1,n)fac[i]=fac[i-1]*i;
        invf[n]=fac[n].inv();suf[n]=k-n;
        per(i,n,1)invf[i-1]=invf[i]*i;
        pre[0]=k;
        rep(i,1,n)pre[i]=pre[i-1]*(k-i);
        suf[n]=k-n;
        per(i,n-1,0)suf[i]=suf[i+1]*(k-i);
        mint ret;
        rep(i,0,n)ret+=ve[i]*(i>0?pre[i-1]:1)*(i<n?suf[i+1]:1)*invf[i]*invf[n-i]*(n-i&1?-1:1);
        return ret;
    }
    mint pw[N+50];
    string val[N];
    mint mv[N];
    int n;
    mint f[N][N][3],g[N][N][3];
    mint calc(ll l,ll r,int len){
        f[0][0][0]=mv[0],g[0][0][0]=1;
        rep(i,1,n-1){
            int sz=val[i].size();
            rep(j,0,i){
                f[i][j][0]=f[i][j][1]=f[i][j][2]=0;
                g[i][j][0]=g[i][j][1]=g[i][j][2]=0;
                f[i][j][0]+=(f[i-1][j][0]+f[i-1][j][1]+f[i-1][j][2])*mv[i];
                g[i][j][0]+=f[i-1][j][0]+f[i-1][j][1]+f[i-1][j][2];
                if(j){
                    f[i][j][1]+=g[i-1][j-1][0]*pw[sz];
                    g[i][j][1]+=g[i-1][j-1][0];
                }
                f[i][j][1]+=f[i-1][j][1]*pw[len+sz]+g[i-1][j][1]*pw[sz];
                g[i][j][1]+=g[i-1][j][1];
                f[i][j][2]+=(f[i-1][j][0]+f[i-1][j][2])*pw[len+sz]+(g[i-1][j][0]+g[i-1][j][2])*mv[i];
                g[i][j][2]+=g[i-1][j][0]+g[i-1][j][2];
            }
        }
        mint ans=0;
        /*
        for(ll i=l;i<=r;++i){
            mint pw=1;
            rep(j,0,n-1){
                mint v=f[n-1][j][0]+f[n-1][j][1]+f[n-1][j][2];
                ans+=pw*v;
                pw*=i;
            }
        }
        */
        vector<mint> pw(n+2,1); 
        rep(j,0,n-1){
            mint v=f[n-1][j][0]+f[n-1][j][1]+f[n-1][j][2];
            vector<mint> ve(n+2);
            rep(i,0,n+1)ve[i]=v*pw[i];
            rep(i,1,n+1)ve[i]+=ve[i-1];
            ans+=lagrange(ve,r-l); 
            rep(i,0,n+1)pw[i]*=l+i;
        } 
        return ans;
    }
    mint work(ll n){
        mint ans=0;
        ll pw=1;
        for(int i=1;;++i){
            pw*=10;
            if(n<pw){
                ans+=calc(pw/10,n,i);
                return ans;
            }
            ans+=calc(pw/10,pw-1,i);
        }
        return 114514;
    }
    void main(){
        pw[0]=1;
        rep(i,1,2050)pw[i]=pw[i-1]*10;
        string s;
        cin>>s;
        s+='?';
        string t;
        for(auto ch:s){
            if(ch=='?')val[n++]=t,t="";
            else t+=ch;
        }
        repn(i,n){
            mint &x=mv[i];x=0;
            for(auto ch:val[i])x=x*10+(ch-'0');
        }
        ll l,r;
        cin>>l>>r;
        cout<<work(r)-work(l-1)<<'\n';
    }
}
```
