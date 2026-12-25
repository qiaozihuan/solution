挺好玩的题。

图片较丑陋，勿喷。

## 思路

首先看到 $d\le 4$ 想到分讨，接着页面往下滑看到分值，发现，竟然 $d=1$ 和 $d=3$ 分值最低，那么就先考虑一下这两个吧。

当 $d=1$ 时：

可以想到一定是构造很多 T 字形，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/z9pq94gw.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

如果 $n\mod 4 \neq 0$，就在整个图形的顶部加上 $n\mod 4$ 数量的格子，总数量为：

$$\begin{cases}
\lfloor\frac{n}{4}\rfloor\times 2+1\quad(n\mod 4=0)\\
\lfloor\frac{n}{4}\rfloor\times 2+2\quad(n\mod 4\neq 0)\\
\end{cases}$$

如果 $n=1$，特判输出 $0$，就行了。

当 $d=3$ 时：

可以想到如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/u5v4816m.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

![](https://cdn.luogu.com.cn/upload/image_hosting/x4m6qj1g.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

上下红色格子是不满足的，绿格子是满足的，则总数为 $n-4$，只需要特判 $n$ 是 $1,2,3,4$ 的情况即可。

因此也能看出为什么 $d=1$ 比 $d=3$ 分值高。

接下来就是分值较高的 $d=2$ 和 $d=4$ 的情况。

当 $d=2$ 时：

我们可以按如下方法构造：

当 $n$ 为偶数时：

![](https://cdn.luogu.com.cn/upload/image_hosting/ed8zukc8.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

可以构造一个环，那么总数为 $n$，不能再优了。

当 $n$ 为奇数时：

![](https://cdn.luogu.com.cn/upload/image_hosting/yqxqgc1b.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

可以用一个正方形加上一个环，总数为 $n-1$。

易证，这两个方法都可行且最优，之后只需要特判 $d$ 的一些情况就行了（自己想一想是哪些情况）。

当 $d=4$ 时：

构造一个如下图的菱形：

![](https://cdn.luogu.com.cn/upload/image_hosting/ifir3vmd.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

但是，如果菱形没有涂满当前这一层怎么办呢？

如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/0tjdztvu.png?x-oss-process=image/resize,m_lfit,h_250,w_275)

那就只需要求出点数不超过 $n$ 的最大完整菱形有几个点（紫色部分），再算出还要涂的点数（红色部分）就行了。

定义图中带圆圈的格子为轴格，则跨过他需要耗费一个效率，且图中最右边的红格子第一个不会产生贡献，需要减一，具体见代码。

时间复杂度每次是 $O(1)$，总复杂度 $O(T)$。

## 代码

```cpp
cin>>T;
while(T--){
    cin>>n>>d;
    if(d==1){
        if(n==1)cout<<"0\n"; //特判
        else if(n%4==0)cout<<n/4*2+1<<"\n"; //情况一
        else cout<<n/4*2+2<<"\n"; //情况二
    }
    else if(d==2){
            if(n==1||n==2)cout<<"0\n";
            else if(n==3)cout<<"1\n";
            else if(n==4||n==6)cout<<"4\n";
            else if(n==5)cout<<"3\n";
            else if(n==7)cout<<"6\n";
            else if(n==9)cout<<"7\n"; //一堆特判
            else if(n&1)cout<<n-1<<"\n"; //情况一
            else cout<<n<<"\n"; //情况二
    }
    else if(d==3){
        if(n==1||n==2||n==3)cout<<"0\n";
        else if(n==4)cout<<"1\n"; //特判
        else cout<<n-4<<"\n";
    }
    else{
        if(n<=4)cout<<"0\n"; //特判
        else{
            int r=(int)((sqrt(2.0*n-1)-1)/2); //求最大菱形的半径
            int k=n-(2*r*r+2*r+1); //求还需要涂的点数 (红色部分)
            if(k==4*(r+1)){ //如果没有红色部分
                r++; //这一层算在内
                k=0; //置 0
            }
            if(k==0)cout<<2*r*r-2*r+1<<"\n"; //满了直接输出点数
            else cout<<2*r*r-2*r+1+k-k/(r+1)-1<<"\n"; //总点数先加上需要涂的 k 个格子, 再减去跨过轴格的代价; 因为第一个点凑不出来, 不会产生贡献, 再减去一
        }
    }
}
```

完结撒花。
