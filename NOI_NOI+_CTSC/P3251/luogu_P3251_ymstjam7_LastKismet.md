状态与元素序列成双射，转移成树状。

超过阈值的集合均不能往回走且为叶子，其余都是双向边。集合总个数实际上是不多的，跑一下大致在 $10^6$。

设计 $f(x)$ 表示到达点 $x$ 的期望天数，你发现叶子很不好处理，考虑转而设计为从 $x$ 到达叶子的期望天数。
$$
f(x)=1+Pf(fa_x)+\frac{1-P}{|son(x)|}\sum_{y\in son(x)}f(y)
$$
直接高消显然爆了。对于这类树上消元问题，一个技巧是将 $f(x)$ 表示为关于 $f(fa_x)$ 的一个一次函数 $kf(fa_x)+b$，到根节点时就有 $f=b$，然后如果需要依次往下代入即可。

我们记 $sk_x=\sum_{y\in son(x)}k_y,sb_x=\sum_{y\in son(x)}b_y$，移项得到：
$$
f(x)=\frac{P}{1-\frac{1-P}{|son(x)|}sk_x}f(fa(x))+\frac{\frac{1-P}{|son(x)|}sb_x+1}{1-\frac{1-P}{|son(x)|}sk_x}
$$
就做完了。注意根节点时特殊有 $P=0$。

```cpp
const int N=55;

flt p;int t,n;
int a[N];

pair<flt,flt> dfs(int b,int s){
    if(s>t)return {0,0};
    flt sk=0,sb=0,fr=(1-(s?p:0))/(n-b+1);
    rep(i,b,n){auto [k,b]=dfs(i,s+a[i]);sk+=k,sb+=b;}
    return {(s?p:0)/(1-fr*sk),(fr*sb+1)/(1-fr*sk)};
}

void INIT(){}
void MAIN(){
    cin>>t>>n;
    rep(i,1,n)cin>>a[i];sort(a+1,a+1+n,[&](int a,int b){return a>b;});
    cout<<dfs(1,0).sec<<'\n';
}
```
