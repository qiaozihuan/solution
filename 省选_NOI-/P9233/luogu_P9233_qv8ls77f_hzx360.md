**前言**：感谢审核大大百忙中审核 MnZn 题解。


------------


看到有关颜色统计的问题第一反应就是**莫队**（蒟蒻只会根号算法）。

深搜遍历树，以结点时间戳为下标，以其颜色为值，得到一个序列，然后就是正常的莫队了。

唯一需要改的地方就是莫队的 update，这里有几种方法：

1. 维护区间颜色出现次数的最大和最小值，若两个值相等那么颜色平衡。考虑到莫队每次都是单点更新，颜色出现次数每次只会加 $1$ 或减 $1$，所以可以用链表维护颜色从小到大的出现次数。

部分代码：
```
//s[0].ne=m+1,s[m+1].pre=0,t[m+1]=INF;(m是颜色的最大值)
void update(int x,int ad){
	if(ad==1){
		t[x]++;
		if(t[x]==1){
			s[x].ne=s[0].ne,s[x].pre=0;
			s[s[0].ne].pre=x,s[0].ne=x;
		}
		else{
			if(t[x]>t[s[x].ne]){
				int p=s[x].pre,q=s[s[x].ne].ne;
				s[p].ne=s[x].ne;
				s[s[x].ne].pre=p,s[s[x].ne].ne=x;
				s[q].pre=x;
				s[x].pre=s[x].ne,s[x].ne=q;
			}
		}
	}
	else{
		t[x]--;
		if(!t[x]) s[0].ne=s[x].ne;
		else{
			if(t[x]<t[s[x].pre]){
				int p=s[s[x].pre].pre,q=s[x].ne;
				s[p].ne=x;
				s[s[x].pre].pre=x,s[s[x].pre].ne=q;
				s[q].pre=s[x].pre;
				s[x].ne=s[x].pre,s[x].pre=p;
			}
		}
	}
}
```


------------

2. 维护有多少不同的颜色出现次数，假如一个颜色出现了 $a$ 次，另一个出现了 $b$，还有一个颜色也出现了 $b$ 次，那么就有 $2$ 种不同的出现次数。若颜色平衡则：不同的颜色出现次数必须为 $1$。

部分代码：
```
int t[N],show[N],res;
void update(int x,int ad){
	if(ad==1){
		if(t[x]){
			show[t[x]]--;
			if(!show[t[x]]) res--;
		}
		t[x]++;
		show[t[x]]++;
		if(show[t[x]]==1) res++;
	}
	else{
		show[t[x]]--;
		if(!show[t[x]]) res--;
		t[x]--;
		if(t[x]){
			show[t[x]]++;
			if(show[t[x]]==1) res++;
		}
	}
}
```


------------

3.维护有多少个出现次数为 $i$ 的颜色，用 $show_i$ 表示。若处理完一段区间。取区间内一个颜色 $c$，若 $show_{t_c} \times t_c$ 等于区间长度 $len$ ，则该区间颜色平衡（其中 $t_i$ 是颜色 $c$ 出现的次数）。这个很好证明。

部分代码：
```
int t[N],show[N],res;
void update(int x,int ad){
	if(ad==1){
		if(t[x]) show[t[x]]--;
		t[x]++;
		show[t[x]]++;
	}
	else{
		show[t[x]]--;
		t[x]--;
		if(t[x]) show[t[x]]++;
	}
}
```


------------

我用的是第二种，这里是完整代码：

[code](https://www.luogu.com.cn/paste/165d8128)

完结撒花 QAQ。
