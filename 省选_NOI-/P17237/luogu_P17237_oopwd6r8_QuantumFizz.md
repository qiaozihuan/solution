~~旷野大计算削弱版~~

必会公式：和差化积公式、积化和差公式。

:::warning[定义域说明]
在本题中，所有反三角函数都能满足其定义域，因为 $a,b\in \left[0.09,0.1\right]$，不会超过反三角函数的定义域范围。
:::

设 $\alpha=\arcsin a,\beta=\arcsin b$，于是 $a=\sin \alpha,b=\sin \beta$。

## Task1：A+B Problem
由于我们只能用乘法和三角函数来计算 $a+b$，我们容易想到利用和差化积转换原式：
$$
\displaystyle a+b=\sin \alpha+\sin \beta=2\sin\frac{\alpha+\beta}{2}\cos\frac{\alpha-\beta}{2}
$$

由于我们不允许使用加法节点计算 $\alpha+\beta$ 和 $\alpha-\beta$，我们应该进一步把它们用乘积的形式表示出来：

对于 $\alpha+\beta$，我们注意到两角和余弦公式及其变形：
$$
\begin{aligned}
  \cos(\alpha+\beta) &= \cos \alpha \cos \beta -\sin \alpha \sin \beta \\
                 &= \cos \alpha \cos \beta(1-\tan \alpha \tan \beta)
\end{aligned}
$$

:::info[两角和余弦公式变形证明]
对于两角和余弦公式一般形式：
$$
\cos(\alpha+\beta) = \cos \alpha \cos \beta -\sin \alpha \sin \beta
$$
对等号右边提取公因式得：
$$
\displaystyle\cos(\alpha+\beta) = \cos \alpha \cos \beta (1-\frac{\sin \alpha \sin \beta}{\cos \alpha \cos \beta})①
$$
由正切函数定义可得 $\displaystyle\tan\alpha=\frac{\sin\alpha}{\cos\alpha},\displaystyle\tan\beta=\frac{\sin\beta}{\cos\beta}$，代入①式中可得：
$$
\boxed{\cos(\alpha+\beta)=\cos\alpha\cos\beta\big(1-\tan\alpha\tan\beta\big)} 
$$
:::
对于形如 $1-x$ 的代数式，我们可以用半角公式继续变形：
$$
\displaystyle 1-x=2\sin^2(\frac{\arccos x}{2})②
$$

再对 $\displaystyle \cos \frac{\alpha-\beta}{2}$ 用半角公式变形：
$$
\displaystyle\cos\frac{\alpha-\beta}{2} =\cos\frac{\alpha}{2}\cos\frac{\beta}{2}\left(1+\tan\frac{\alpha}{2}\tan\frac{\beta}{2}\right)
$$

对于形如 $1+x$ 的代数式，我们还可以用半角公式继续变形：
$$
\displaystyle 1+x=2\cos^2(\frac{\arccos x}{2})③
$$
:::info[$1±x$ 三角变换公式证明]
### 公式②证明：
令 $\theta =\arccos x,\theta\in[0,\pi]$，由反余弦函数定义可得 $\cos \theta=\cos(\arccos x)=x$。

由半角正弦公式可得：
$$
\displaystyle\sin^2 \frac{\theta}{2} = \frac{1-\cos\theta}{2}
$$
将 $\theta=\arccos x$ 代入可得：
$$
\displaystyle\sin^2\left( \frac{\arccos x}{2} \right) = \frac{1-x}{2}
$$
整理可得：
$$ 
\displaystyle\boxed{1-x = 2\sin^2\left( \frac{\arccos x}{2} \right)} 
$$
### 公式③证明：
依旧令 $\theta=\arccos x$，同理可得 $\cos\theta=x$。

由半角余弦公式可得：
$$
\displaystyle \cos^2 \frac{\theta}{2} = \frac{1+\cos\theta}{2} 
$$
将 $\theta=\arccos x$ 代入可得：
$$ 
\displaystyle\cos^2\left( \frac{\arccos x}{2} \right) = \frac{1+x}{2} 
$$
整理可得：
$$ 
\displaystyle\boxed{1+x = 2\cos^2\left( \frac{\arccos x}{2} \right)} 
$$
:::
计算过程没有用到加法节点。
## Task2：A*B Problem
由于我们只能用加法和三角函数来计算 $ab$，我们容易想到利用积化和差转换原式：
$$
\cos(\alpha-\beta)-\cos(\alpha+\beta)=2\sin \alpha\sin \beta=2ab
$$

其中减法和除以 $2$ 操作需要额外处理一下：

取相反数可用公式 $-x=\arcsin(\sin(x+\pi))$；

计算 $\displaystyle\frac{x}{2}$ 可用倒数实现：
$$
\frac x2=\cot\left(\arctan\frac{2}{x}\right),\frac{1}{x}=\cot(\arctan x).
$$

:::info[$\displaystyle\frac{1}{x}$ 和 $\displaystyle\frac{x}{2}$ 三角变换公式证明]
### 证明 $\displaystyle\frac{1}{x}=\cot(\arctan x)$：
令 $\theta=\arctan x$，由反正切定义可得 $\tan \theta=x$。

由余切定义得：
$$
\displaystyle\cot \theta=\frac{1}{\tan \theta}
$$
将 $\theta=\arctan x$ 回代可得：
$$ 
\displaystyle\boxed{\frac{1}{x}=\cot(\arctan x)} 
$$

### 证明 $\displaystyle \frac{x}{2}=\cot\left(\arctan \frac{2}{x}\right)$：
令 $\displaystyle t=\frac{2}{x}$，代入上式可得：
$$
\displaystyle\frac{1}{t}=\cot(\arctan t)
$$
整理可得：
$$ 
\displaystyle \boxed{\frac{x}{2}=\cot\left(\arctan \frac{2}{x}\right)} 
$$

这两个公式成立需要满足 $x\neq 0$。
:::
计算过程没有用到乘法节点。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
#define int long long
#define ull unsigned long long
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define per(i,a,b) for(int i=(a);i>=(b);--i)
#define pii pair<int,int>
#define pb push_back
#define fi first
#define se second
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int t;
    cin>>t;
    if(t==1){
        cout<<"41\n";
        cout<<"3 1 asin\n";
        cout<<"3 2 asin\n";
        cout<<"3 3 cos\n";
        cout<<"3 4 cos\n";
        cout<<"3 3 sec\n";
        cout<<"3 4 sec\n";
        cout<<"2 1 2\n";
        cout<<"2 9 7\n";
        cout<<"2 10 8\n";
        cout<<"3 11 acos\n";
        cout<<"0 0.5\n";
        cout<<"2 12 13\n";
        cout<<"3 14 sin\n";
        cout<<"2 15 15\n";
        cout<<"0 2\n";
        cout<<"2 16 17\n";
        cout<<"2 5 6\n";
        cout<<"2 19 18\n";
        cout<<"3 20 acos\n";
        cout<<"2 21 13\n";
        cout<<"3 22 sin\n";
        cout<<"2 3 13\n";
        cout<<"2 4 13\n";
        cout<<"3 24 cos\n";
        cout<<"3 24 sin\n";
        cout<<"3 24 sec\n";
        cout<<"2 27 28\n";
        cout<<"3 25 cos\n";
        cout<<"3 25 sin\n";
        cout<<"3 25 sec\n";
        cout<<"2 31 32\n";
        cout<<"2 29 33\n";
        cout<<"3 34 acos\n";
        cout<<"2 35 13\n";
        cout<<"3 36 cos\n";
        cout<<"2 37 37\n";
        cout<<"2 38 17\n";
        cout<<"2 26 30\n";
        cout<<"2 40 39\n";
        cout<<"2 23 41\n";
        cout<<"2 42 17\n";
    } 
    else{
        cout<<"19\n";
        cout<<"3 1 asin\n";
        cout<<"3 2 asin\n";
        cout<<"0 3.14159265358979\n";
        cout<<"1 4 5\n";
        cout<<"3 6 sin\n";
        cout<<"3 7 asin\n";
        cout<<"1 3 8\n";
        cout<<"3 9 cos\n";
        cout<<"1 3 4\n";
        cout<<"3 11 cos\n";
        cout<<"1 12 5\n";
        cout<<"3 13 sin\n";
        cout<<"3 14 asin\n";
        cout<<"1 10 15\n";
        cout<<"3 16 atan\n";
        cout<<"3 17 cot\n";
        cout<<"1 18 18\n";
        cout<<"3 19 atan\n";
        cout<<"3 20 cot\n";
    }
    return 0;
}
```

:::
