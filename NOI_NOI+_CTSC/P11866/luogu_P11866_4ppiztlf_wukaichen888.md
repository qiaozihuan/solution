首先考虑链如何构造，两个空位交替赋值连边即可。

对于树，假如剖掉一条链，那么需要的空位应该是所有新树需要的空位的最大值加上一。

考虑关于树的大小剖链，每次选取重心，以及重心最大、次大子树的重链，以得到一条经过重心的链。

考虑树的大小的变化，发现当重心有三个大小相等子树时最劣，此时大小变为原来的 $\frac{1}{3}$，总共需要 $\lfloor\log_3\frac{2n+1}{5}\rfloor+2$ 个空位。

具体构造时当前链滚动连边，同时遍历子树，每个点向相邻上层点连边即可。

时间复杂度 $O(n\log n)$，常数类似点分治。

idea 来源：graphomata。

贡献 [_fewq](https://www.luogu.com.cn/user/819212) 与 [zfx_VeXl6](https://www.luogu.com.cn/user/555301) 提供的修改建议。

---

以下是数据生成器节选，加号表示数据组合，希望有帮助。

```cpp
if(T==1)  tree=rnd_tree(n,qwq::rand);
if(T==2)  tree=rnd_tree(n,qwq::lian);
if(T==3)  tree=rnd_tree(n,qwq::juhua);
if(T==4)  tree=rnd_tree(n,qwq::binary);
if(T==5)  tree=rnd_tree(n,qwq::binomial);
if(T==6)  tree=rnd_tree(n,qwq::maomaochong(20));
if(T==7)  tree=rnd_tree(n,qwq::maomaochong(60));
if(T==8)  tree=rnd_tree(n,qwq::AT_abc293_h);
if(T==9)  tree=rnd_tree(n,qwq::qujian(1,50));
if(T==10) tree=rnd_tree(n,qwq::qujian(1,2000));
if(T==11) tree=rnd_tree(n,qwq::qujian(50,50));
if(T==12) tree=rnd_tree(n,qwq::qujian(2000,2000));
if(T==13) tree=rnd_tree(n,qwq::qujian(45,50));
if(T==14) tree=rnd_tree(n,qwq::qujian(1950,2000));
if(T==15) tree=rnd_tree(n,qwq::na12xy);
if(T==16) tree=rnd_tree(n,qwq::buhuimingming1);//6+8
if(T==17) tree=rnd_tree(n,qwq::changpou(2));
if(T==18) tree=rnd_tree(n,qwq::changpou(4));
if(T==19) tree=rnd_tree(n,qwq::buhuimingming2);//16+18
if(T==20) tree=rnd_tree(n,qwq::buhuimingming3);//16+18
if(T==21) tree=rnd_tree(n,qwq::rand);
if(T==22) tree=rnd_tree(n,qwq::rand);
if(T==23) tree=rnd_tree(n,qwq::rand);
if(T==24) tree=rnd_tree(n,qwq::rand);
if(T==25) tree=rnd_tree(n,qwq::rand);
```
