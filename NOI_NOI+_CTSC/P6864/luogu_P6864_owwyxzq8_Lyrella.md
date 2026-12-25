# 思路

我们可以先考虑模拟整个过程，或者更简单一点，我们去计算一个已经确定的串。

比如现在有一个串：$(((()()())))()()$，我们观察这个串的最外层是三个并列的括号，我们可以得到一共 ${3\times4\over2}=6$ 种选择方法。

然后再看到最前面的那个 $(((()()())))$，对于最外层的括号我们可选可不选，所以最外层每多一对括号就会多一种方法。

于是考虑对每次操作维护一个括号串的后缀存在多少个连续的括号，记做 $\operatorname{suf}$，然后答案 $\operatorname{ans}_i=\operatorname{ans}_{i-1}+\operatorname{suf}_i$，如果是第二种操作就直接答案加一。

现在考虑第三种操作。我们会回溯到之前的某次操作中，但是操作三可能会嵌套，所以我们需要进行路径压缩。然后根据**嵌套的奇偶性**我们需要处理一些撤销与撤销之前的撤销的神秘操作。

具体怎么撤销，就是把刚刚做的操作倒着做回去，比如操作一就把答案和后缀都减去之前的后缀长加一；操作二就直接答案减一。

但是这些操作都有后效性，也就是前面的操作会对后面的答案与后缀产生影响（废话），直接暴力做复杂度是 $O(n^2)$。

考虑优化。注意到我们做一二操作的时候的转移与之前的数值无关，这启发我们用数据结构去**维护操作**，注意不是操作后的值。

对于两种不同的操作我们可以用矩阵表示。发现之前的式子 $\operatorname{ans}_i=\operatorname{ans}_{i-1}+\operatorname{suf}_i$ 等式右边不同阶，考虑把 $\operatorname{suf}_i$ 写成 $\operatorname{suf}_{i-1}+1$ 然后就可以做了。
因为有三操作的存在，也就是需要修改，所以上线段树维护转移矩阵即可，复杂度 $O(n\log n\omega^3)$，其中 $\omega$ 的大小由个人习惯决定。

（比如我写的时候脑抽多加了一层无用的信息）

代码如下：

```cpp
struct Matrix{
	int n, m; ll a[4][4];
	void clr(){n = m = 0; for(int i = 0; i < 4; ++i)for(int j = 0; j < 4; ++j)a[i][j] = 0;}
    friend Matrix operator * (Matrix x, Matrix y){
        Matrix res; res.clr(); res.n = x.n; res.m = y.m;
        for(int i = 0; i < 4; ++i)for(int j = 0; j < res.m; ++j)
            for(int k = 0; k < 4; ++k)res.a[i][j] += x.a[i][k] * y.a[k][j];
        return res;
    }
	void init(){n = m = 4; for(int i = 0; i < 4; ++i)a[i][i] = 1;}
	void output(){for(int i = 0; i < n; ++i, puts(""))for(int j = 0; j < m; ++j)printf("%d ", a[i][j]);}
}f1 = {4, 4, 1, 0, 0, 1, 0, 0, 0, 0, 1, 0, 1, 1, 0, 0, 0, 1},
f2 = {4, 4, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 1, 1, 0, 0, 0, 1},
I = {4, 4, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1}, t[N << 2],
s = {4, 1, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1}, ans;
int n, opt[N], id[N];

int ls[N << 2], rs[N << 2], nd, rt;

void upd(int x){
    if(rs[x])t[x] = t[rs[x]] * t[ls[x]];
    else t[x] = t[ls[x]];
}
void mdf(int &x, int l, int r, int pos, short o){
    if(! x)x = ++nd;
    if(l == r){
        if(o == 1)t[x] = f1;
        if(o == 2)t[x] = f2;
        if(o == 3)t[x] = I;
        return;
    }
    int mid = l + r >> 1;
    if(pos <= mid)mdf(ls[x], l, mid, pos, o);
    else mdf(rs[x], mid + 1, r, pos, o);
    upd(x);
}

signed main(){
    n = rd();
    for(int i = 1; i <= n; ++i){
        opt[i] = rd();
        if(opt[i] == 3){
            id[i] = rd(); if(opt[id[i]] == 3)id[i] = - id[id[i]];
            if(id[i] > 0)mdf(rt, 1, n, id[i], 3);
            else mdf(rt, 1, n, - id[i], opt[- id[i]]);
            mdf(rt, 1, n, i, 3);
        }
        else if(opt[i] ^ 2)mdf(rt, 1, n, i, 1);
        else mdf(rt, 1, n, i, 2);
        ans = t[1] * s;
        printf("%lld\n", ans.a[2][0]);
    }
    return 0;
}
```
