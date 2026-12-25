### 题目大意

给定 $n$ 个数字 $x_1,\dots,x_n$，你添加至少 $1$ 个，至多 $k$ 个数字 $y_1,\dots,y_l(1\le l \le k)$，使得有 $(x_1 + \dots + x_n + y_1 + \dots + y_l)^2 = x_1^2 + \dots + x_n^2 + y_1^2 + \dots + y_l^2$。

### 题解

简单数学题。

我们把这些数字的和的平方直接拆开，会得到：

$$
\sum x_i^2 + 2\sum_{i=1}^n \sum_{j=i+1}^n x_ix_j
$$

如果我们希望最后构造出来的和的平方等于平方和，那么 $2\sum_{i=1}^n \sum_{j=i+1}^n x_ix_j = 0$ 是充要的。

我们如果直接考虑添加多个数字是困难的，所以我们先化简一下问题：如果 $k=1$，该如何处理。

考虑加入 $y$ 以后，贡献会发生什么变化，显然会增加：

$$
y^2 + 2y\sum x_i
$$

那么我们可以非常容易的得到如下式子：

$$
\begin{aligned}
-2y\sum x_i &= 2\sum_{i=1}^n \sum_{j=i+1}^n x_ix_j \\ 
y &= -\frac{\sum_{i=1}^n \sum_{j=i+1}^n x_ix_j}{\sum x_i}
\end{aligned}
$$

而 $k=1$ 有解显然就是 $y$ 为整数，注意特判 $\sum x_i = 0$ 时的情况即可。

那 $k=2$ 呢？我们考虑按照上面的方法构造，我们设 $s_1 = \sum x_i,s_2 = \sum x_i^2$，则可以列出如下表达式：

$$
\begin{aligned}
(s_1+a+b)^2 &= s_1^2 + a^2 + b^2 + 2a\times s_1 + 2b\times s_1 + 2ab\\
s_2 + a^2 + b^2 &= s_1^2 + a^2 + b^2 + 2a\times s_1 + 2b\times s_1 + 2ab \\
s_2 &= s_1^2 + 2a\times s_1 + 2b\times s_1 + 2ab \\
s_2 - s_1^2 &= 2a\times s_1 + 2b\times s_1 + 2ab
\end{aligned}
$$

此处，我们希望右侧的式子变成容易构造的形式，考虑先进行消元，我们考虑保留 $b$，消去 $a$：

$$
\begin{aligned}
s_2 - s_1^2 &= 2a\times s_1 + 2b\times s_1 + 2ab \\
s_2 - s_1^2 &= 2b(s_1+a) + 2a\times s_1 \\
2b(s_1+a)&=s_2 - s_1^2 - 2a\times s_1 \\
b &= \frac{s_2 - s_1^2 - 2a\times s_1}{2(s_1+a)}
\end{aligned}
$$

注意到以 $2(s_1+a)$ 作为分母是比较麻烦的，所以我们不妨设 $s_1+a = 1$，则有 $a = 1-s_1$，然后就有：

$$
\begin{aligned}
b &= \frac{s_2-s_1^2-2s_1(1-s_1)}{2} \\
&= \frac{s_2-s_1^2-2s_1+2s_1^2}{2} \\
&= \frac{s_1^2-2s_1+s_2}{2}
\end{aligned}
$$

~~然后你就发现这题变成了 MO 题~~，我们考虑证明 $2\mid s_1^2 + s_2$，其实也很简单：

$$
s_1^2 + s_2 = 2\sum x^2 + 2\sum_{i=1}^n \sum_{j=i+1}^n x_ix_j
$$

然后我们就发现这么构造恒有解，那简直太好了，直接下班。

### 代码

```cpp
void solve(){
    ll n,k;
    cin>>n>>k;
    cout<<"Case #"<<cases<<": ";
    ll s1 = 0,s2 = 0;
    ffor(i,1,n){
        ll x;
        cin>>x;
        s1 += x;s2 += x*x;
    }
    if(k == 1){
        if(s1 == 0){//corner case
            if(s2 == 0){
                cout<<0<<endl;
            }else{
                cout<<"IMPOSSIBLE"<<endl;
            }
            return ;
        }
        ll fz = (s1*s1 - s2)/2,fm = s1;
        if(fm == 0||fz%fm!=0){
            cout<<"IMPOSSIBLE"<<endl;
            return;
        }cout<<-fz/fm<<endl;
    }else{
        cout<<(1-s1)<<__<<(s1*s1-2*s1+s2)/2<<endl;
    }
}
```
