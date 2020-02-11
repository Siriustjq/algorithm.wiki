说来这道题已经接触了一段时间了，LRU算法一直没有总结。首先说一下什么是LRU：最近最少使用页面置换算法。简而言之，就是最近最不常用到的缓存、变量、页面等淘汰掉。
算法的核心思想就是Hashtable加双链表，之所以不用Hashmap的原因就是HashMap是线程不安全的。

    import java.util.Hashtable;
    public class LRUCache {

    class DLinkedNode {
    int key;
    int value;
    DLinkedNode prev;
    DLinkedNode next;
    }

    private void addNode(DLinkedNode node) {
    /**
     * Always add the new node right after head.永远在头结点后去加新的节点
     */
    node.prev = head;
    node.next = head.next;

    head.next.prev = node;
    head.next = node;
    }
    private void removeNode(DLinkedNode node){
    /**
     * Remove an existing node from the linked list.非常经典的去除某个特定节点的算法
     */
    DLinkedNode prev = node.prev;
    DLinkedNode next = node.next;

    prev.next = next;
    next.prev = prev;
    }
    private void moveToHead(DLinkedNode node){ //把某个特定的节点插入到头结点后面
    /**
     * Move certain node in between to the head.
     */
    removeNode(node);
    addNode(node);
    }
    private DLinkedNode popTail() {//弹出链表最后一个元素
    /**
     * Pop the current tail.
     */
    DLinkedNode res = tail.prev;
    removeNode(res);
    return res;
    }
    private Hashtable<Integer, DLinkedNode> cache =
          new Hashtable<Integer, DLinkedNode>();
    private int size;
    private int capacity;
    private DLinkedNode head, tail;

    public LRUCache(int capacity) { //维护一个双链表
    this.size = 0;
    this.capacity = capacity;

    head = new DLinkedNode();
    // head.prev = null;

    tail = new DLinkedNode();
    // tail.next = null;

    head.next = tail;
    tail.prev = head;
    }

    public int get(int key) {
    DLinkedNode node = cache.get(key);
    if (node == null) return -1;

    // move the accessed node to the head;
    moveToHead(node);

    return node.value;
    }

    public void put(int key, int value) {
    DLinkedNode node = cache.get(key);

    if(node == null) {
      DLinkedNode newNode = new DLinkedNode();
      newNode.key = key;
      newNode.value = value;

      cache.put(key, newNode);
      addNode(newNode);

      ++size;

      if(size > capacity) {
        // pop the tail
        DLinkedNode tail = popTail();
        cache.remove(tail.key);
        --size;
      }
    } else {
      // update the value.
      node.value = value;
      moveToHead(node);
        }
      }
    }
//注意，这里的头节点就是一个吉祥物，永远头结点都在那儿，不会被更换，新的节点进来会插入到头结点后面
/**
* LRUCache 对象会以如下语句构造和调用:
* LRUCache obj = new LRUCache(capacity);
* int param_1 = obj.get(key);
* obj.put(key,value);
*/