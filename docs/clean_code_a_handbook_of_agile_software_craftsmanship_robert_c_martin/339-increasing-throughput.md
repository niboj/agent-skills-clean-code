# Increasing Throughput

333
Increasing Throughput

• It allows for better performance—You can swap out a thread-safe server for a non-
thread safe one in the case of single-threaded deployment, thereby avoiding all 
overhead.
• It reduces the possibility of error—All it takes is for one programmer to forget to lock 
properly.
• It enforces a single policy—The policy is in one place, the server, rather than many 
places, each client.
• It reduces the scope of the shared variables—The client is not aware of them or how 
they are locked. All of that is hidden in the server. When things break, the number of 
places to look is smaller.

What if you do not own the server code?

• Use an ADAPTER to change the API and add locking

public class ThreadSafeIntegerIterator {
    private IntegerIterator iterator = new IntegerIterator();

public synchronized Integer getNextOrNull() {
        if(iterator.hasNext())
            return iterator.next();
        return null;
    }
}
• OR better yet, use the thread-safe collections with extended interfaces

Increasing Throughput

Let’s assume that we want to go out on the net and read the contents of a set of pages from
a list of URLs. As each page is read, we will parse it to accumulate some statistics. Once
all the pages are read, we will print a summary report.
The following class returns the contents of one page, given a URL.

public class PageReader {
  //...
  public String getPageFor(String url) {
    HttpMethod method = new GetMethod(url);

try {
      httpClient.executeMethod(method);
      String response = method.getResponseBodyAsString();
      return response;
    } catch (Exception e) {
      handle(e);
    } finally {
      method.releaseConnection();
    }
  }
}

334
Appendix A: Concurrency II

The next class is the iterator that provides the contents of the pages based on an iterator of
URLs:

public class PageIterator {
  private PageReader reader;
  private URLIterator urls;

public PageIterator(PageReader reader, URLIterator urls) {
    this.urls = urls;
    this.reader = reader;
  }

public synchronized String getNextPageOrNull() {
    if (urls.hasNext())
      getPageFor(urls.next());
    else
      return null;
  }

public String getPageFor(String url) {
    return reader.getPageFor(url);
  }
}

An instance of the PageIterator can be shared between many different threads, each
one using it’s own instance of the PageReader to read and parse the pages it gets from the
iterator. 
Notice that we’ve kept the synchronized block very small. It contains just the critical
section deep inside the PageIterator. It is always better to synchronize as little as possible
as opposed to synchronizing as much as possible.

Single-Thread Calculation of Throughput

Now lets do some simple calculations. For the purpose of argument, assume the following:

• I/O time to retrieve a page (average): 1 second
• Processing time to parse page (average): .5 seconds
• I/O requires 0 percent of the CPU while processing requires 100 percent.

For N  pages being processed by a single thread, the total execution time is 1.5 sec-
onds * N. Figure A-1 shows a snapshot of 13 pages or about 19.5 seconds.

Figure A-1
Single thread

![Image extraite page 365](./images/image-048.png)
