<script>
import emailjs from '@emailjs/browser';

export default {
    name: 'ContactUs',
    data() {
        return {
            formData: {
                name: '',
                email: '',
                message: '',
                honeypot: ''
            },
            isSubmitting: false,
            lastSubmitTime: null,
            submitCount: 0,
            cooldownPeriod: 60000, // 1 minute in milliseconds
            maxSubmissions: 3 // Max 3 submissions per hour
        }
    },
    mounted() {
        // Load submission data from localStorage
        const savedData = localStorage.getItem('contactFormData');
        if (savedData) {
            const { lastSubmitTime, submitCount } = JSON.parse(savedData);
            this.lastSubmitTime = lastSubmitTime;
            this.submitCount = submitCount;

            // Reset count if more than 1 hour has passed
            const oneHour = 3600000;
            if (Date.now() - lastSubmitTime > oneHour) {
                this.submitCount = 0;
            }
        }
    },
    methods: {
        checkRateLimit() {
            const now = Date.now();

            // Check if user has exceeded max submissions per hour
            if (this.submitCount >= this.maxSubmissions) {
                const savedData = JSON.parse(localStorage.getItem('contactFormData'));
                const timeSinceFirst = now - savedData.lastSubmitTime;
                const oneHour = 3600000;

                if (timeSinceFirst < oneHour) {
                    const remainingTime = Math.ceil((oneHour - timeSinceFirst) / 60000);
                    alert(`You've reached the submission limit. Please try again in ${remainingTime} minutes.`);
                    return false;
                }
                // Reset if hour has passed
                this.submitCount = 0;
            }

            // Check cooldown between submissions (1 minute)
            if (this.lastSubmitTime) {
                const timeSinceLast = now - this.lastSubmitTime;
                if (timeSinceLast < this.cooldownPeriod) {
                    const remainingSeconds = Math.ceil((this.cooldownPeriod - timeSinceLast) / 1000);
                    alert(`Please wait ${remainingSeconds} seconds before submitting again.`);
                    return false;
                }
            }

            return true;
        },

        updateRateLimit() {
            this.lastSubmitTime = Date.now();
            this.submitCount++;

            // Save to localStorage
            localStorage.setItem('contactFormData', JSON.stringify({
                lastSubmitTime: this.lastSubmitTime,
                submitCount: this.submitCount
            }));
        },

        sendEmail() {
            // Check honeypot
            if (this.formData.honeypot !== '') {
                console.log('Bot detected!');
                return;
            }

            // Check rate limit
            if (!this.checkRateLimit()) {
                return;
            }

            // Prevent double submission
            if (this.isSubmitting) {
                return;
            }

            this.isSubmitting = true;
            console.log('Sending data:', this.formData);

            emailjs.send(
                'service_tk7qzlc',
                'template_yhf26lk',
                {
                    name: this.formData.name,
                    email: this.formData.email,
                    message: this.formData.message
                },
                'RW_uLsS4xSjsa2Kx6'
            )
                .then((result) => {
                    console.log('SUCCESS!', result);
                    alert('Message sent successfully!');

                    // Update rate limit
                    this.updateRateLimit();

                    // Reset form
                    this.formData.name = '';
                    this.formData.email = '';
                    this.formData.message = '';
                    this.formData.honeypot = '';
                })
                .catch((error) => {
                    console.log('FAILED...', error);
                    alert('Failed to send message. Please try again.');
                })
                .finally(() => {
                    this.isSubmitting = false;
                });
        },
    }
}
</script>

<template>
    <section class="contact">
        <header class="contact-head">
            <h1 class="brush-title">Get in touch</h1>
            <p class="hand">commissions, collaborations or just a hello</p>
        </header>

        <div class="page-wrap">
            <div class="paper form-card">
                <p class="form-description">
                    Have a question or want to work together? Write me a letter &mdash; I'll answer as soon as the paint
                    dries.
                </p>

                <form @submit.prevent="sendEmail">
                    <!-- Honeypot field -->
                    <div class="honeypot-field">
                        <label for="website">Website</label>
                        <input type="text" id="website" name="website" v-model="formData.honeypot" tabindex="-1"
                            autocomplete="off">
                    </div>

                    <div class="form-group">
                        <label for="name" class="form-label">Your name</label>
                        <input type="text" id="name" v-model="formData.name" placeholder="Vincent" required
                            class="form-input">
                    </div>

                    <div class="form-group">
                        <label for="email" class="form-label">Your email</label>
                        <input type="email" id="email" v-model="formData.email" placeholder="you@example.com" required
                            class="form-input">
                    </div>

                    <div class="form-group">
                        <label for="message" class="form-label">Your message</label>
                        <textarea id="message" v-model="formData.message" rows="6" placeholder="Dear Mikkel..." required
                            class="form-input"></textarea>
                    </div>

                    <button type="submit" :disabled="isSubmitting" class="paint-btn">
                        {{ isSubmitting ? 'Sending...' : 'Send message' }}
                    </button>
                </form>
            </div>
        </div>
    </section>
</template>

<style scoped>
.contact-head {
    text-align: center;
    padding: 3.5rem 1rem 3rem;
}

.contact-head .hand {
    display: block;
    margin-top: 1rem;
}

.form-card {
    max-width: 680px;
    margin: 0 auto;
}

.form-description {
    margin: 0 0 1.5rem;
}

.honeypot-field {
    position: absolute;
    left: -9999px;
    opacity: 0;
    height: 0;
    overflow: hidden;
}

.form-group {
    margin-bottom: 1.3rem;
}

.form-label {
    display: block;
    font-family: var(--font-hand);
    font-size: 1.5rem;
    color: var(--burnt);
    line-height: 1.2;
}

/* Fields look like lines drawn on paper */
.form-input {
    width: 100%;
    padding: 0.5rem 0.2rem;
    font-family: var(--font-body);
    font-size: 1.05rem;
    color: var(--ink);
    background: transparent;
    border: 0;
    border-bottom: 3px solid var(--ultramarine);
    border-radius: 0;
    outline: none;
    transition: border-color 0.2s, background-color 0.2s;
}

.form-input:focus {
    border-color: var(--ochre);
    background: rgba(194, 90, 99, 0.1);
    box-shadow: none;
}

textarea.form-input {
    resize: vertical;
    border: 3px solid var(--ultramarine);
    border-radius: 4px 10px 4px 10px;
    padding: 0.7rem;
}
</style>
