# aws-s3-website-hosting
Hosted a static website on Amazon S3, configuring buckets, ACLs, and bucket policies to serve files publicly on the internet.
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Victor Njogu  
**Email:** victornjogu24@gmail.com

---

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

### Project overview

In this project, I hosted a static website on Amazon S3. I took on this project to get hands-on experience with one of AWS's most widely used services and to understand how cloud storage can be used beyond just storing files.

### Tools and concepts

The main service I used was Amazon S3 (Simple Storage Service) for storing and publicly hosting website files. Key concepts I picked up:

Amazon S3: Cloud storage service for storing and hosting website files
S3 Buckets: Storage containers for files with globally unique names
Static Website Hosting: S3 feature that serves files via a public URL
ACLs: Rules controlling who can access individual objects in a bucket
Block Public Access: Default setting that keeps S3 objects private
Bucket Policies: JSON rules giving precise control over object permissions
Bucket Versioning: Retains multiple versions of uploaded files
AWS Regions: Geographic AWS locations; I chose Frankfurt as it's closest to Kenya
Bucket Endpoint: Public URL generated when static website hosting is enabled

### Time, challenges, and wins

This project took me approximately an hour The most challenging part was understanding the bucket policies.It was most rewarding to see I could host a website that was publicly available on the internet.

---

## How I Set Up an S3 Bucket

### What I did in this step

I started by navigating to the Amazon S3 console and creating a new bucket to use as the storage space for my website files.

### How long it took to create the bucket

Creating an S3 bucket took me about 10 minutes.

### Region selection

The Region I picked for my S3 bucket was Frankfurt because this is because it it the closest to my country (Kenya).

### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means that the name of your S3 bucket cannot match any other S3 bucket in the entire wolrd.

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### What I did in this step

In this step, I will upload two files to my S3 bucket index.html: The main landing page of the website
Image assets folder: Contains all the supporting resources (images, icons, etc.) that the HTML file references

### Files I uploaded

I uploaded two files to my S3 bucket: index.html: The main landing page of the website
Image assets folder: Contains all the supporting resources (images, icons, etc.) that the HTML file references

### How the files work together

Both files are necessary for this project as the index.html will be the main landing page of the website and the folder contains all the website's resources.

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

### What I did in this step

In this step, I will Cofigure my S3 bucket for static webhosting because I want to get a publicly available website link.

### Understanding website hosting

Website hosting means making it accessible to anyone on the internet not just stored on my local machine. By enabling static website hosting on S3, I was essentially telling AWS: "Take these files and make them available at a public URL."

### How I enabled website hosting

To enable website hosting with my S3 bucket, I went to the properties tab in my S3 bucket and scrolled all the way down and enabled static webhosting 

### Access Control Lists (ACLs)

I enabled ACLs (Access Control Lists) during the bucket setup. These are rules that define who can access specific objects in a bucket. Enabling them was necessary so I could later make individual files public.

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which is a URL that allows you show your files directly from an Amazon S3 storage bucket in a web browser.

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw a "403 FORBIDDEN" error.The reason for this error was the access control lists we had set earlier (ACLs). The objects in this case were private by default and thus the error.

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

### What I did in this step

In this step, I will make my websites files in S3 publicly available because I want them to be seen by the public on the internet.

### How I resolved the 403 error

To resolve the 403 error, I selected all the uploaded files and folders and made them publicly accessible using ACLs. After that, refreshing the endpoint URL loaded the website perfectly.

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

### What I did in this extension

In this project extension I'm about to setup a bucket policy and test it. I'm doing this so that to prevent people including myself from deleting my index.html file.

### Understanding bucket policies

An alternative to ACLs are bucket policies, are rules which determine who is allowed or not allowed to do something. The benefit of using bucket policies is you have better and more precise control for what people are allowed to do or not do while ACLs are useful for controlling public access to individual files and folders in the bucket.

![Image](http://learn.nextwork.org/sincere_maroon_witty_monstera_deliciosa/uploads/aws-host-a-website-on-s3_sm2sm2sm)

### What my bucket policy does

My policy used an explicit Deny effect on the s3:DeleteObject action, targeting index.html specifically. When I tried to delete the file through the console to test it, I got a "Failed to delete objects" error exactly what I was hoping to see.

---

---
