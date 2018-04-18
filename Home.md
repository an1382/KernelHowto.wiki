## Timer

    #include <linux/kernel.h>
    #include <linux/module.h>
    #include <linux/timer.h>

    MODULE_LICENSE("GPL");

    static struct timer_list my_timer;

    void my_timer_callback( unsigned long data )
    {
         /* do your timer stuff here */
    }

    int init_module(void)
    {
        /* setup your timer to call my_timer_callback */
        setup_timer(&my_timer, my_timer_callback, 0);
        /* setup timer interval to 200 msecs */
        mod_timer(&my_timer, jiffies + msecs_to_jiffies(200));
        return 0;
    }

    void cleanup_module(void)
    {
        /* remove kernel timer when unloading module */
        del_timer(&my_timer);
        return;
    }

## Linux 4.0 introduces Live Kernel Patching

It allows kernel patches to be applied while the kernel is still running. By avoiding the need for rebooting the system with a new kernel that contains the desired patches.
 
"/proc/cmdline" example:
http://lxr.free-electrons.com/source/samples/livepatch/livepatch-sample.c

### Test:

Default:

    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# cat /proc/cmdline
    BOOT_IMAGE=/boot/vmlinuz-4.2.0-040200-generic root=UUID=3043d009-52ef-43f1-bb83-5f6013376845 ro 
    find_preseed=/preseed.cfg auto noprompt priority=critical locale=en_US quiet

insmod:

    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# insmod livepatch-sample.ko
    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# cat /sys/kernel/livepatch/livepatch_sample/enabled 
    1
    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# cat /proc/cmdline
    this has been live patched

Disable this livepatching via sysfs interface:

    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# echo 0 > /sys/kernel/livepatch/livepatch_sample/enabled 
    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# cat /proc/cmdline
    BOOT_IMAGE=/boot/vmlinuz-4.2.0-040200-generic root=UUID=3043d009-52ef-43f1-bb83-5f6013376845 ro 
    find_preseed=/preseed.cfg auto noprompt priority=critical locale=en_US quiet

Enable this livepatching via sysfs interface:

    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# echo 1 > /sys/kernel/livepatch/livepatch_sample/enabled 
    root@ubuntu:/usr/src/linux-4.2/samples/livepatch# cat /proc/cmdline
    this has been live patched


