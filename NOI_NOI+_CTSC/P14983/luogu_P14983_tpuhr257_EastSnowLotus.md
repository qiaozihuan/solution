先假装没有平局情况。那么问题相当于一个竞赛图的三元环计数，根据经典结论，假设 $i$ 的出度为 $deg_i$，那么答案为 $\binom n3-\sum\binom{deg_i}2$。于是难点在于求出 $deg_i$。

记三种手势分别为 $1,2,3$，且 $1$ 能打败 $2$，$2$ 能打败 $3$，$3$ 能打败 $1$。那么假设两个人出三种手势的概率分别为 $(p_1,p_2,p_3)$ 和 $(q_1,q_2,q_3)$，不难发现前者胜利的条件：

$$
\begin{array}{rcl}
p_1q_2+p_2q_3+p_3q_1&>&p_2q_1+p_3q_2+p_1q_3\\
p_1q_2+p_2q_3+p_3q_1-p_2q_1-p_3q_2-p_1q_3&>&0\\
p_1(q_2-q_3)+p_2(q_3-q_1)+p_3(q_1-q_2)&>&0\\
(p_1-p_2)(q_2-q_3)-(p_2-p_3)(q_1-q_2)&>&0\\
(p_1-p_2,p_2-p_3)\times(q_2-q_3,q_1-q_2)&>&0
\end{array}
$$

最后一行的意思是转化成 $(p_1-p_2,p_2-p_3)$ 这个形式的向量然后做叉积。

不难发现这只与每个人对应向量的极角有关，此时一个人能打过的所有人就是极角排序之后一个区间，因此排序之后双指针扫一遍即可。

实际上是可以存在各种各样很乱的平局情况的，众所周知两个向量叉积为 $0$ 当且仅当它们共线，对应到极角就是值相等或者相反。

先处理值相等的情况，我们直接把所有值相等的合并成一个大点，记录它对应了多少个原来的点 $cnt_i$。那么我们的公式也要改一下，首先 $\binom n3$ 要变为 $\sum_{i<j<k}cnt_icnt_jcnt_k$，这个可以通过扫一遍计算。

接下来原来的 $\binom{deg_i}2$ 会变成 $\sum_{x<y,i\to x,i\to y}cnt_xcnt_y$，把它改成 $\frac 12\left[(\sum_{i\to x}cnt_x)^2-\sum_{i\to x}cnt_x^2\right]$，双指针扫的时候动态维护这两个式子即可。

于是还有值相反的情况。假设我们现在发现 $i$ 和 $p$ 的值相反，那么我们要额外去掉的贡献其实是 $i\to x\to p$ 的情况（显然 $i\to x$ 和 $x\to p$ 只会同时成立），于是答案就是 $cnt_icnt_p\sum_{i\to x}cnt_x$。直接减掉即可。

最后注意 $(0,0)$ 不存在极角，不过因为它叉积出来结果必定为 $0$ 所以可以直接将其删去。

```cpp
int n,m;
struct nd{ll p[4];long double va;int cnt;}a[300005],b[600005];
ll ans;
bool win(int x,int y){
	ll va=
	b[x].p[1]*(b[y].p[2]-b[y].p[3])+
	b[x].p[2]*(b[y].p[3]-b[y].p[1])+
	b[x].p[3]*(b[y].p[1]-b[y].p[2]);
	return va>0;
}

void __INIT__(){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);}
void __SOLVE__(){
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=3;j++)cin>>a[i].p[j];
		if(a[i].p[1]==a[i].p[2]&&a[i].p[2]==a[i].p[3])a[i].va=114514;// 特判 (0,0)
		else a[i].va=atan2l(a[i].p[2]-a[i].p[3],a[i].p[1]-a[i].p[2]);
	}
	sort(a+1,a+n+1,[&](nd x,nd y){return x.va<y.va;});
	m=ans=0;
	for(int i=1;i<=n;i++){
		if(a[i].va==114514)continue;
		if(!m||a[i].va!=b[m].va)b[++m]=a[i];
		++b[m].cnt;// 合并相同的部分
	}
	ll s1=0,s2=0;
	for(int i=1;i<=m;i++){
		ans+=s2*b[i].cnt;
		s2+=s1*b[i].cnt;
		s1+=b[i].cnt;
	}
	for(int i=1;i<=m;i++)b[m+i]=b[i];
	ll s=b[1].cnt,ss=b[1].cnt*b[1].cnt;
	int p=1;
	for(int i=1;i<=m;i++){
		if(p<i){
			p=i;
			s=b[i].cnt;
			ss=b[i].cnt*b[i].cnt;
		}
		while(win(i,p+1))++p,s+=b[p].cnt,ss+=1ll*b[p].cnt*b[p].cnt;// 双指针
		s-=b[i].cnt,ss-=1ll*b[i].cnt*b[i].cnt;
		ans-=b[i].cnt*(s*s-ss)/2;
		if(!win(p+1,i)&&p+1!=i+m){// 需要额外减掉的部分
			ans-=b[i].cnt*b[p+1].cnt*s;
		}
	}
	cout<<ans<<"\n";
}
```
