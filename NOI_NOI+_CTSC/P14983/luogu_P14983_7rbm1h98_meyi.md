考虑第 $i$ 头牛和第 $j$ 头牛对战时的所有情况，显然每种情况的概率的分母均为 $(h_i+p_i+s_i)(h_j+p_j+s_j)$，所以可以先通分，就只剩下分子了。

第 $i$ 头牛获胜的分子为 $h_is_j+p_ih_j+s_ip_j$，而第 $j$ 头牛获胜的分子是对称的，为 $h_js_i+p_jh_i+s_jp_i$。那么第 $i$ 头牛获胜的概率更高等价于 $h_is_j+p_ih_j+s_ip_j>h_js_i+p_jh_i+s_jp_i$。

开始推式子：
$$
h_is_j+p_ih_j+s_ip_j>h_js_i+p_jh_i+s_jp_i\\
h_is_j+p_ih_j+s_ip_j-(h_js_i+p_jh_i+s_jp_i)>0\\
h_i(s_j-p_j)+p_i(h_j-s_j)+s_i(p_j-h_j)>0\\
h_i(s_j-p_j)+p_i(h_j-s_j)+s_i(p_j-s_j)+s_i(s_j-h_j)>0\\
(h_i-s_i)(s_j-p_j)+(p_i-s_i)(h_j-s_j)>0\\
(h_i-s_i)(s_j-p_j)-(h_j-s_j)(s_i-p_i)>0
$$

容易发现，如果我们令二维向量 $a_i=(h_i-s_i,s_i-p_i)$，那么原式等价于 $a_i\times a_j>0$，其中 $\times$ 为叉积。

考虑几何意义，$a_i\times a_j>0$ 等价于以原点为端点，$a_i$ 为方向向量的射线，逆时针旋转到以原点为端点，$a_j$ 为方向向量的射线，所旋转的角度非 $0$ 且小于 $\pi$。但有一个特例是 $a_i=(0,0)$，显然零向量的叉积一定是 $0$，不存在合法方案，所以出现零向量应直接忽略。

所以，对于任意不合法方案的三头牛对应的向量，一定存在至少一个向量，使得它对应的射线逆时针旋转到其他两头牛对应的射线的角度均不超过 $\pi$。

如果不存在共线（指两个向量对应的射线完全一致）的向量，那么将向量极角排序后双指针统计每个向量往后 $\pi$ 的角度中选两个向量的方案数，即为不合法方案数。对于 $a_i$，第一个不在往后 $\pi$ 的角度中的向量 $a_j$ 一定满足要么 $a_i\times a_j<0$，要么 $j=i$（也即绕了一圈回来）。

对于共线向量，不妨设某个向量为 $(x,y)$，根据斜率相关知识可知，令 $g=\gcd(|x|,|y|)$，那么与 $(x,y)$ 共线的向量 $(x',y')$ 一定有 $\left(\dfrac{x}{g},\dfrac{y}{g}\right)=\left(\dfrac{x'}{g'},\dfrac{y'}{g'}\right)$。将除以 $g$ 视作规范化，我们可以得到若干形如 $(规范化后的向量,出现次数)$ 的二元组，那么对这些二元组做上面的双指针，把出现次数当成权值，也即每种选法的贡献不再是 $1$，而是三个元素的出现次数的乘积，即可得到不合法方案数。总方案数显然为任选三个元素的出现次数的乘积之和，相减即为合法方案数。

总时间复杂度 $\mathcal O(n\log n)$。没有看出来黑在哪。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define fi first
#define se second
struct vec2d{
    ll x,y;
    inline vec2d(ll x=0,ll y=0):x(x),y(y){}
    inline ll cross(const vec2d &rhs)const{return x*rhs.y-y*rhs.x;}
    inline bool operator==(const vec2d &rhs)const{return x==rhs.x&&y==rhs.y;}
    inline int quad()const{
        if(x>0&&y>=0)return 1;
        if(x<=0&&y>0)return 2;
        if(x<0&&y<=0)return 3;
        if(x>=0&&y<0)return 4;
        return 0;
    }
};
int main(){
    int t_case=1;
    scanf("%d",&t_case);
    while(t_case--){
        int n;
        scanf("%d",&n);
        vector<vec2d>a;
        while(n--){
            int h,p,s;
            scanf("%d%d%d",&h,&p,&s);
            if(h!=s||s!=p){
                int g=gcd(abs(h-s),abs(s-p));
                a.emplace_back((h-s)/g,(s-p)/g);
            }
        }
        n=a.size();
        sort(a.begin(),a.end(),[&](const vec2d &x,const vec2d &y){
            return x.quad()!=y.quad()?x.quad()<y.quad():x.cross(y)>0;
        });
        vector<pair<vec2d,int>>b;
        for(int i=0,j;i<n;i=j){
            j=i+1;
            while(j<n&&a[i]==a[j])++j;
            b.emplace_back(a[i],j-i);
        }
        n=b.size();
        b.insert(b.end(),b.begin(),b.end());
        ll ans=0,l=0,v=0;
        for(int i=0,j=0,k=0,u=0;i<n;++i){
            if(j<=i)j=i+1,k=l=0;
            while(j<i+n&&b[i].fi.cross(b[j].fi)>=0)l+=1ll*k*b[j].se,k+=b[j++].se;
            ans-=b[i].se*l,k-=b[i+1].se,l-=1ll*b[i+1].se*k;
            ans+=b[i].se*v,v+=1ll*b[i].se*u,u+=b[i].se;
        }
        printf("%lld\n",ans);
    }
    return 0;
}
/*
h_i(s_j-p_j)+p_i(h_j-s_j)+s_i(p_j-h_j)

(h_i-s_i)(s_j-p_j)+(p_i-s_i)(h_j-s_j)
(h_i-s_i)(s_j-p_j)-(h_j-s_j)(s_i-p_i)

a_i=(h_i-s_i,s_i-p_i)
a_i x a_j
*/
```
::::
