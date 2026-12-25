## [NOI2024] 集合题解

设 $S_x$ 数字 $x$ 在三元组所出现的编号所构成的集合，设 $H$ 为所有 $S$ 集合构成的集合。

原条件等价于 $H_A=H_B$。感性理解：若相等了，则找到 $H$ 中相等的集合所对应的点，然后对应即可。

集合相等可以用 $\operatorname{hash}$ 来判断。乱搞就可以了。

详细点 $\operatorname{hash}(S_x)=\sum\limits_{v\in S_x} p^v$，$\operatorname{hash}(H)=\sum\operatorname{hash2}(\operatorname{hash}(S_x))$。

$\operatorname{hash2}$ 就是防止冲突。

你会 $O(1)$ 判断后就简单了，你维护一个双指针，记录最长的满足的区间。

类似一个莫队，当你加入或删除一个数 $x$ 时，把 $\operatorname{hash}(S_x)$ 重新算一下，对于 $\operatorname{hash}(H)$ 先把以前的 $\operatorname{hash}(S_x)$ 删去，再把新的加入进来。

时间复杂度 $O(n+q)$。

评价：转化不容易想到但正确性十分显然，$\operatorname{hash}$ 十分典，但没遇过就着了。双指针挺显然的。

为什么不是 $\operatorname{hash(H)}$ 不是乘积呢？因为用的自然溢出，除法不好搞。

```cpp
void change(int x,int loc,bool op,int val){
	unsigned long long &tmp=hash[op][x];
	if(tmp&&mp.find(tmp)!=mp.end())H[op]-=pw[mp[tmp]];
	unsigned long long shi=pw[loc]*val;
	tmp+=shi;
	if(tmp&&mp.find(tmp)==mp.end())mp[tmp]=++tot;
	if(tmp)H[op]+=pw[mp[tmp]];
}
void work(int i,int op){
	change(a[i].x,i,0,op),change(b[i].x,i,1,op),
	change(a[i].y,i,0,op),change(b[i].y,i,1,op),
	change(a[i].z,i,0,op),change(b[i].z,i,1,op);
}
signed main(){
	read(n,m,q);pw[0]=1;
	for(int i=1;i<=12*n;++i)pw[i]=pw[i-1]*P;
	for(int i=1;i<=n;++i)read(a[i].x,a[i].y,a[i].z);
	for(int i=1;i<=n;++i)read(b[i].x,b[i].y,b[i].z);
	for(int l=1,r=0;l<=n;){
		for(;r<l;)++r,work(r,1);
		for(;r<=n&&H[0]==H[1];)r++,work(r,1);
		work(r,-1);r--;ans[l]=r;work(l,-1);l++;
	}
	for(;q--;){
		int x,y;read(x,y);
		puts(ans[x]>=y?"Yes":"No");
	}
	return 0;
}
```
