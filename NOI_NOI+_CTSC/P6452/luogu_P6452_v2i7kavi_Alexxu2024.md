~~模拟赛中喜提暴力分。~~

### 暴力做法

可以使用时间复杂度为平方级别的算法。第一想法当然是枚举每个点然后判断是否能看见。没做过[仪仗队](https://www.luogu.com.cn/problem/P2158)，不会莫比乌斯反演，我一开始的判断的想法是算出一次函数解析式。设目前点坐标为 $(x,y)$，算出 $y=\frac{a}{b} x+c\ (x\ge0)$，其中 $\frac{a}{b}$ 为最简分数。然后判断 $b$ 是否等于 $x$。因为 $\frac{a}{b}$ 是最简分数，$y$ 为整数，$x$ 为正整数，所以 $x$ 为 $b$ 的倍数。若 $(x,y)$ 能被看见，因为观测点的横坐标为 $0$，所以显然 $x$ 应为满足条件的最小正整数，即 $x=b$。

### 一个性质

做完后进一步思考，用一些惊人的注意力即可发现，一条一次函数上的两个点 $(x_1,y_1)$ 和 $(x_2,y_2)$ 能被互相看见（**即为这条函数上相邻两个整点**）只需满足 $\gcd(|x_1-x_2|,|y_1-y_2|)=1$。

### 性质证明

设 $(x_1,y_1)$ 和 $(x_2,y_2)$ 均在直线 $y=\frac{a}{b} x+c$ 上，其中 $\frac{a}{b}$ 为最简分数（即 $a,b$ 互质）。

不妨设 $x_1<x_2$。

#### 必要性

若能被互相看见，则这两个点为这条函数上相邻两个整点。观察函数，发现 $x$ 每增加 $b$，$y$ 随之增加 $a$。又因为 $\frac{a}{b}$ 为最简分数，则要想从 $(x_1,y_1)$ 到下一个相邻整点，则 $x_1$ 要加 $b$，$y_1$ 要加 $a$，变为 $(x_1+a,y_1+b)$。又因为 $x_1<x_2$ 且 $(x_1,y_1)$ 与 $(x_2,y_2)$ 相邻，所以 $x_2=x_1+a,y_2+y_1+b$。所以 $\gcd(|x_1-x_2|,|y_1-y_2|)=\gcd(|a|,|b|)=1$，得证。

#### 充分性

若 $\gcd(|x_1-x_2|,|y_1-y_2|)=1$，则它们在函数上必相邻。

同必要性证明中的分析，$|x_1-x_2|$ 必为 $b$ 的倍数，$|y_1-y_2|$ 必为 $a$ 的倍数，且 $\frac{|x_1-x_2|}{b}=\frac{|y_1-y_2|}{a}$，且该值为正整数。设该值为 $k$，则 $\gcd(|x_1-x_2|,|y_1-y_2|)=\gcd(ka,kb)$。又因为 $\gcd(|x_1-x_2|,|y_1-y_2|)=1$，所以 $\gcd(ka,kb)=1$。因为 $a,b$ 互质，所以 $\gcd(k,k)=1$。所以 $k=1$，即那两个点相邻，得证。

### 正解

发现 $A,B$ 很小，考虑枚举 $[A,B]$ 之间的整数（纵坐标）。

对于每个坐标 $y$，按上面的性质可得要求所有的横坐标 $x$ 使得 $\gcd(x,y-(-A))=1$ 或 $\gcd(x,y-B)=1$。即算在 $[1,L]$ 范围内有多少数与 $y-(-A)$ 或 $y-B$ 互质。这就很简单了，分解质因数，暴力容斥即可。因为一个数 $n$ 的质因数不超过 $\log_2(n)$ 个，所以枚举量较小。

至于既满足 $\gcd(x,y-(-A))=1$ 又满足 $\gcd(x,y-B)=1$ 的数的个数，当然是满足 $\gcd(x,\text{lcm}(y-(-A),y-B))=1$ 的数的个数。

### 代码

```cpp
#include <bits/stdc++.h>
#define endl '\n'
#define int long long
using namespace std;
inline int lcm(int x,int y){
    return ((x)*(y)/__gcd((x),(y)));
}
inline int work(int x,int y){
	if(y==0){
		return 1;
	}
	// y=abs(y);
	// cerr << y << endl;
    y=abs(y);
    vector<int> v;
    int frac=2;
    //cout << y << ": ";
    while(frac*frac<=y&&y>1){
        if(y%frac==0){
            v.emplace_back(frac);
            while(y%frac==0){
                y/=frac;
            }
        }
        frac++;
    }
    if(y>1){
        v.emplace_back(y);
    }
    
    // for(int i:v){
        // cerr << i << " ";
    // }
    // cerr << "\\n";
    // cerr << endl;
    int R=(1<<(v.size()))-1,ans=0;
    //cout << R << " ";
    for(int S=0;S<=R;S++){
        int tmp=1,cnt=0;
        for(int i=0;i<v.size();i++){
            if((S>>i)&1){
                cnt++;
                tmp*=v[i];
            }
        }
        // cerr << S << " " << (cnt&1?"-":"") << x/tmp << endl;
        if(cnt&1){
            ans-=x/tmp;
        }
        else{
            ans+=x/tmp;
        }
    }
    // cerr << ans << endl;
    // cerr << "---------------\n";
    return ans;
}
signed main(){
    //freopen("T3.in","r",stdin);
    //freopen("T3.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    int A,B,L;
    cin >> A >> B >> L;
    int ans1=0,ans2=0,ans3=0;

    for(int y=-A;y<=B;y++){
        // cerr << "now trying " << y << endl;
        int tmp1=work(L,y+A);
        int tmp2=work(L,y-B);
        // int LCM=lcm(y-1,);
        // LCM=lcm(LCM,y);
        int tmp3=work(L,lcm(y+A,y-B));
        // cerr << tmp1 << " " << tmp2 << " " << tmp3 << endl;
        ans3+=tmp3;
        ans2+=tmp1+tmp2-2*tmp3;
        ans1+=L-tmp1-tmp2+tmp3;
        // cerr << "---------------------------------------------\n";
    }
    cout << ans1 << endl << ans2 << endl << ans3;
    return 0;
}
/*
gcd(x,y+A)==1 求x
*/
```
